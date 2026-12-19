---
name: council-review
description: Convene a multi-model advisory council in T3 Code for independent verdicts on any question, plan, decision, document, design, or code, then synthesize agreements, disagreements, and recommended next steps. The work council is GPT-6.3 Astra (fast, with a GPT-6.1 Sol fallback) on Codex Work, Gemini 4 Neon Fast on Kilo Work, and Claude Fable 5.2 (fast) on Claude Work; the personal council is Claude Opus 5.5 on Claude Personal and GPT-6.3 Astra on Codex Personal; all run at high effort. Use when the user says "council", "council review", or "ask the council", or wants independent opinions from several AI models or providers. Advice only; neither the members nor you take action. Do not use for single-agent idea challenges or premortems (idea-challenger, premortem) or for posting PR reviews (review-for-me).
---

# Council review

Get independent verdicts from several models on separate providers, then synthesize them for the user.

- The council gives advice only. Members research and judge; they never change anything.
- You chair: you brief the members, collect their verdicts, and synthesize them.
- Do not act on the recommendations within this skill.

## Members

The user picks a council by provider set: "work providers" (or "work") or "personal providers" (or "personal"). If
the user names neither, ask which one before you launch. Never mix the two sets unless the user names a member from
the other set.

### Work council

| Member | Provider display name | `providerInstanceId` | `model` | `options` |
| --- | --- | --- | --- | --- |
| GPT-6.3 Astra | Codex Work | `codex_work` | `gpt-6.3-astra` | `{"reasoningEffort": "high", "serviceTier": "priority"}` |
| Gemini 4 Neon Fast | Kilo Work | `acpRegistry_kilo` | `kilo/google/gemini-4-neon-fast` | `{"effort": "high"}` |
| Claude Fable 5.2 | Claude Work | `claudeAgent` | `claude-fable-5-2` | `{"effort": "high", "fastMode": true}` |

Codex Work fallback: if Codex Work does not list `gpt-6.3-astra`, use `gpt-6.1-sol` on Codex Work with the same
options. Tell the user before launch that the seat uses the fallback. This is the only approved fallback.

### Personal council

| Member | Provider display name | `providerInstanceId` | `model` | `options` |
| --- | --- | --- | --- | --- |
| Claude Opus 5.5 | Claude Personal | `claudeAgent_claude_personal` | `claude-opus-5-5` | `{"effort": "high"}` |
| GPT-6.3 Astra | Codex Personal | `codex` | `gpt-6.3-astra` | `{"reasoningEffort": "high", "serviceTier": "default"}` |

The personal council has no Gemini member. Do not add one.

### Fast mode

- Codex exposes fast mode as `serviceTier: "priority"`. Codex Personal defaults to `priority`, so the personal Astra
  seat sets `serviceTier: "default"` explicitly. Codex Work defaults to `default`, so the work Codex seat sets
  `serviceTier: "priority"` explicitly.
- Claude exposes fast mode as `fastMode: true`.
- Gemini's fast mode is a separate model, which the catalog labels "Gemini 4 Neon (Fast)".

### Resolving members

User choices:

- If the user names a member, model, provider, effort, or fast mode, use it for that seat.
- Keep the chosen council's settings for the other seats.

Catalog lookup:

- Call `orchestrator_capabilities` before the first `delegate_task`.
- If a member's model is not in the short list, call it again with `search`. Make no other repeat calls.

Matching:

- Match each member by provider display name and model name, not by ID.
- If the catalog's IDs differ from the table, use the catalog's IDs for the matched provider and model.
- Use each model's own option IDs. Confirm that every option value in the table is listed for that model.

### Gemini on Kilo Work

- Kilo Work may list Gemini's `effort` option only after it has started a session.
- If the option is missing, call `orchestrator_capabilities` again with `search` before you treat the member as
  unavailable.
- Leave Gemini's `mode` option at its default (`code`).

### Unavailable members

A member is unavailable when any of these is true:

- Its provider or model is missing or disabled.
- Its provider lists a constraint.
- Its provider reports `canRunChildTask: false`.
- Its provider is not yours and reports `canRunCrossProviderChildTask: false`.

Never substitute a provider instance, model, effort, or fast mode, except the Codex Work fallback above. "Claude Work" is not "Claude Personal", and
"Codex Work" is not "Codex Personal". No other GPT model, and no GPT model on another provider instance, may fill the Codex Work
seat. Plain Gemini 4 Neon, or Gemini 4 Neon Fast on another provider instance, is not the Kilo Work seat. Tell the user
which member is unavailable and why. Ask whether to continue without it or stop.

## Tools

T3 Code exposes these tools to every harness it runs, such as Claude Code, Codex, Grok Build, Pi, and Kilo:

- `orchestrator_capabilities`: resolve the members.
- `delegate_task`: start each member.
- `task_status`: read a member's result after it completes.
- `task_cancel`: stop members you no longer need.

Their names carry a harness-specific prefix, such as `mcp__t3-code__`. Some harnesses defer them. Load them (for
example with ToolSearch) and try each tool once before you treat it as absent.

Start every member with `delegate_task`, including a member on your own provider and model. Every member then gets
the same brief, explicit settings, and lifecycle. Do not use native subagent tools, `t3_thread_send`, or new threads
for members.

Outside T3 Code, use the harness's own subagent tool only if it can run each member's exact model with the table's options.
Otherwise tell the user that the council needs T3 Code, and stop. Never role-play a member or write its verdict
yourself.

## Workflow

### 1. Prepare

1. Identify what the user wants judged and the decision the advice informs.
2. If the question is too vague to judge, ask the user one clarifying question first.
3. Collect the context members need: facts from the conversation, constraints, decisions made, and options ruled out.
4. Collect the materials and criteria: file paths, links, excerpts, and the user's criteria.

### 2. Write one brief

Use the template in "Member brief". Members receive only the brief, not this conversation.

- Make it self-contained.
- Keep it neutral: leave out your own opinion and any preferred answer.
- Model the members. They know only the brief and what they can read. Give every fact they need to judge, then check
  what the wording will lead them to infer: a preferred answer hinted at by loaded words, option order, or more detail
  on one option.
- Include the user's constraints and criteria. Leave out their private motives and your own deliberation unless
  members need them to judge.
- Leave out secrets, credentials, and personal data the members do not need. The brief goes to several providers.

### 3. Launch

1. If the working directory is a git repository, record `git status --porcelain`.
2. In one turn, call `delegate_task` once per member of the chosen council, so all members run in parallel.

Pass these fields to each `delegate_task`:

- `task`: the brief, identical for every member
- `title`: `Council: <member> - <topic>`
- `role`: `review`
- `target`: the member's `providerInstanceId`, `model`, and `options`
- default `isolation` (`shared`, so members can read the workspace) and default async `mode`
- no `runtimeMode` and no `interactionMode`

### 4. Wait and handle interruptions

While members run:

- Follow the `next` guidance that each `delegate_task` result returns.
- Do not poll with `task_status`, sleep, or watchers. When a member completes, read its result with `task_status`.

Member requests:

- If a member asks a question, answer from the brief's context, or ask the user.
- Refuse any member request to edit files, run commands that change state, or contact external systems.

Failures and cancellation:

- If a member fails or times out, report it. Offer to retry that member with a new `delegate_task`.
- Do not replace a failed member with a different model.
- If the user cancels or changes the question, call `task_cancel` for every running member.

### 5. Check the workspace

1. Run `git status --porcelain` again and compare it with the snapshot.
2. If anything changed, tell the user which paths changed during the council and that a member may have changed them.
3. Do not revert anything unless the user asks.

### 6. Synthesize and stop

Reply with the synthesis below, then stop. Act on a recommendation only if the user asks in a later request.

## Member brief

Fill in every placeholder:

```text
You are one of several independent advisors on a council. Advisors from other AI providers receive this same brief.
Give your own verdict. Do not guess what the others will say.

Your role is to advise. Do not take action.
- Allowed: read files, search the web, fetch pages, and run commands that only read state (for example `git log`,
  `ls`, `rg`). Also allowed: <commands the user explicitly approved, or "nothing else">.
- Not allowed: create, edit, move, or delete files; build, test, install, format, or migrate; commit, push, or switch
  branches; open, comment on, or close pull requests or issues; send messages; call APIs that change state.
- Not allowed: start subagents or new threads.
- If you think an action is needed, recommend it instead of doing it.

Topic: <the question or subject, in one or two sentences>
Decision this informs: <what the user will decide with this advice>
Context: <facts, constraints, decisions already made, options ruled out>
Materials: <file paths in the working directory, URLs, pasted excerpts>
Criteria: <the user's criteria, or "use your judgment">

Stay on the topic. Raise a related issue only if it changes your verdict.
Cite a source (file:line or URL) for each factual claim your verdict depends on, and mark claims you could not verify.

Reply in this format:
Verdict: <one-sentence answer>
Confidence: <low | medium | high>
Score: <N/10 for the quality of the subject, or "n/a" if the topic is not something to grade>
Reasoning: <3-6 bullets, strongest first>
Risks and concerns: <bullets, most serious first>
What would change my verdict: <specific evidence or conditions>
Recommendations: <concrete next steps for the user, highest priority first>
Sources: <list>
```

## Synthesis

Reply in chat with:

```markdown
## Council review: <topic>

**Council verdict:** <the consensus answer, or "Split:" followed by the split>

<One short paragraph with the reasoning that matters most for the decision.>

| Member | Verdict | Confidence | Score |
| --- | --- | --- | --- |
| <member> (<settings>) | <one line> | <level> | <N/10, n/a, or no score> |

### Agreement
### Disagreement
### Raised by one member
### Recommended next steps
### Gaps
```

Add one row per member of the chosen council. Label each row with the model, provider, and settings the member
actually ran with, including any user override. For example: `GPT-6.3 Astra, Codex Work (high, fast)` or, with the fallback,
`GPT-6.1 Sol, Codex Work (high, fast, fallback)`,
`Gemini 4 Neon Fast, Kilo Work (high)`, `Claude Fable 5.2, Claude Work (high, fast)`,
`Claude Opus 5.5, Claude Personal (high)`, `GPT-6.3 Astra, Codex Personal (high)`.

Report only what members said:

- Attribute each point to the members who made it.
- Never invent a verdict, score, or source.
- Write `no score` when a member gave none. Mark an absent member as `unavailable` or `failed`.
- Under **Disagreement**, state each side and who holds it. Say which side the cited evidence favors, or that it is
  unresolved.

Weigh and scope the advice:

- Weigh arguments by evidence, not by vote count. Say when a majority view rests on an unverified claim.
- You may check a contested factual claim that the verdict depends on, using read-only tools. Label the result as
  your own check.
- Keep the synthesis on the user's question. Leave out members' tangents unless they change the verdict.
- If you disagree with the council, add a short **Chair's note** after the members' views, labeled as your own view.

Close out:

- Under **Gaps**, list absent members, unverified claims, and missing context that limited the advice.
- Put the results only in your reply. Do not write them to files, PR descriptions, or comments.

## Later rounds

Run another round only when the user asks, for example after they revise the subject.

- The user makes any changes between rounds. You do not, even if they ask for rounds until the council agrees.
- Start a new `delegate_task` for each member with a complete, fresh brief.
- Add what changed since the last round and the last round's main concerns, without naming which member raised them.
- Do not reuse a member's thread with `t3_thread_send`.
- Keep the member table, but replace its Score column with one column per round, for example
  `| Member | Verdict | Confidence | Round 1 | Round 2 |`. Verdict and Confidence show the latest round. Each round
  column shows that round's score, or its verdict when the topic has no score.

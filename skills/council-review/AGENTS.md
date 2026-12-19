# AGENTS.md — council-review skill maintenance

## Purpose

Maintain `SKILL.md` as the contract for convening a multi-model advisory council in T3 Code on any topic: question,
plan, decision, document, design, or code. The skill is adapted from the `council` skill in
[t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/main/skills/council/SKILL.md). Unlike the original, it is
topic-agnostic and advice-only: the chair does not fix code before or after a round, and it does not edit PR
descriptions with results.

## How the skill works

- The user picks a council by provider set; the chair asks when neither is named. Every member runs at high effort.
  - Work: GPT-6.3 Astra on Codex Work in fast mode (`codex_work`, `{"serviceTier": "priority"}`), Gemini 4 Neon Fast
    on Kilo Work (`acpRegistry_kilo`, `kilo/google/gemini-4-neon-fast`), and Claude Fable 5.2 on Claude Work in fast
    mode (`claudeAgent`, `{"fastMode": true}`). If Codex Work does not list `gpt-6.3-astra`, the Codex Work seat
    falls back to `gpt-6.1-sol` with the same options, and the chair tells the user.
  - Personal: Claude Opus 5.5 on Claude Personal (`claudeAgent_claude_personal`) and GPT-6.3 Astra on Codex Personal
    (`codex`, `{"serviceTier": "default"}`, because Codex Personal defaults to `priority`). No Gemini member.
- The chair resolves members with `orchestrator_capabilities`, writes one neutral, self-contained brief, and starts
  every member of the chosen council in parallel with `delegate_task`.
- Members may read files, search the web, and fetch pages. They must not change files or external state.
- The chair compares `git status --porcelain` before and after, then synthesizes a verdict table with agreement,
  disagreement, single-member points, next steps, and gaps.
- Later rounds run only at the user's request, as new `delegate_task` calls. The user, not the chair, changes the
  subject between rounds.

## Safety and behavior contracts

- Advice only. Members and the chair take no action within the skill. Bash is not a sandbox, so the brief's rules
  and the workspace check are the safeguards; report changes and never revert them silently.
- Never substitute a provider instance, model, effort, or fast mode, except the Codex Work fallback, and never mix the work and personal sets
  unless the user names a member. Report unavailable members and ask the user.
- Never fabricate a member verdict, score, or source. Write `no score` when a member gave none.
- Use `delegate_task` for every member, including one on the parent's own provider. Do not use native subagents,
  `t3_thread_send`, or new threads.
- Outside T3 Code, use the harness's own subagent tool only if it can run each exact member model with its table options; otherwise stop.
- Leave `runtimeMode` and `interactionMode` unset. T3 Code says narrow runtime modes wait for human approval rather
  than make a child read-only. Plan interaction mode is untested across the member harnesses.

## Eval and validation

`evals/manifest.json` defines no-tool workflow cases with deterministic checks for work and personal member
resolution, asking when no provider set is named, the advice-only brief, keeping the user's private motives out of the brief, refusal to substitute, the synthesis format, and stopping without action.

Run from the repository root:

```sh
./skill-factory/tools/skill_valid/skill_validate.sh skills/council-review
```

Do not run live harness or model-backed evals without explicit approval. A live council run starts two or three
paid model sessions.

## Change guidelines

- When members, model IDs, provider instance IDs, or option IDs change, update the members tables and synthesis
  label examples in `SKILL.md`, the frontmatter description, and `evals/manifest.json` together.
- The Codex Work GPT-6.1 Sol fallback is the only approved substitution. Remove it once Codex Work reliably lists
  `gpt-6.3-astra`. Do not add other fallbacks without the user's approval.
- Keep the skill harness-agnostic within T3 Code. Refer to T3 tools by base name, and note that prefixes vary.
- Keep trigger wording distinct from `idea-challenger`, `premortem`, and `review-for-me`.
- Do not add steps that let the chair or members implement recommendations.

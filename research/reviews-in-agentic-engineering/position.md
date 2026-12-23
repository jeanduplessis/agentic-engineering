# Position: review in agentic engineering

Every section below was agreed in discussion by 22 December 2026, and revised on 23 December 2026 after a review by three AI models. Sources are in `sources/`; the thinking this started from is in `starting-position.md`. Every quote from an outside source was matched against the original page or document on 23 December 2026. The figures and paraphrases were not all rechecked.

## Scope

- **A general baseline.** This position is meant to apply to most projects. Every project still has to adapt it; no baseline, however good, removes that step. Choices that belong to the project are marked "per project".
- **A minimum, not a limit.** Where this position says what a human does, it states the least they must do. Anyone may do more: read any code, review any change, look at any finding.
- **Frontier models as of end-2026.** Where a supporting finding was measured on older models, the section says so. Findings about how people behave, or about what an agent is able to see and edit, do not depend on the model.

**Assumptions about people.** The position rests on two.

- **People act in good faith.** Review is not designed to stop an engineer who means harm. Security controls and compliance rules handle that. An agent, and anything it has read, is not assumed to act in good faith.
- **People are competent.** Review does not make up for someone who can't do the job. Competent people still make mistakes, so the position relies on checks and runbooks, not on anyone's careful reading.
- **Where these don't hold, the project adapts the baseline.** A project that takes changes from outside the team can't assume good faith. A team with less experienced members needs another place for the teaching review used to do. Section 9 gives defaults for newer engineers and solo owners.

## Why review has to change

Reading every change no longer scales, and reading was never what protected us most.

- **Agents start a large and growing share of changes.** GitHub reports that more than 40% of pull requests began with an agent's draft by September 2026, up from 17% in March. GitHub sells a coding agent, and nobody independent can see the same data.
- **Human review thins out under that volume.** In the one independent study inside a company, the share of pull requests with any human review fell from 89% to 68%, and substantive reviews fell from about 39% to 21%. Silent approvals held at about half of pull requests, so the median reviewer gave roughly twice as many.
- **Most review comments were never about defects.** At Microsoft, 14% were. At Mozilla, 54% of reviewed changes were later implicated in a bug. Review still deterred some: in three open-source projects, components with more review coverage had fewer post-release defects, though that is a correlation.
- **What review gave us was alignment and protection of the system's shape.** Those are what this position sets out to keep.

The harm from thinner review is not proven. In the same company study, reverts and post-merge fixes stayed flat, and both are coarse measures of quality. The case for change rests on the first two points: much of the reading is already not happening, and an approval nobody can stand behind is not a safeguard.

## The position in brief

The numbered sections hold the detail and the evidence.

### What human judgment is, and when it is needed

**Definition.** Human judgment is the set of decisions a person has to make because someone must answer for them. This position has five:

- **Intent:** what we want and why.
- **Shape:** how the system is structured.
- **Proof:** what evidence is enough.
- **Risk:** what may proceed without a human, and what gets fixed, deferred or left.
- **Exceptions:** what to do when the rules don't cover the case.

Most of this judgment is exercised once per rule, check or class of change, not once per change. Humans write the rules and handle what falls outside them; agents apply the rules.

**The test for a single change.** A human is needed when any of these is true:

1. It touches something that always needs one: an irreversible effect, a high-impact domain, a new pattern, or the harness.
2. It fits no authorised class.
3. A required proof is red or missing.
4. The agents can't converge, or they dispute a blocking finding.
5. Someone asks for one. Anyone may, on any change, without giving a reason (section 9).

Otherwise the agent proceeds, and the change's owner answers for it. Section 9 says which parts of item 1 a project may relax, and who sets the evidence for doing so.

**What shrinks and what stays.** How often a human is needed falls as the checks and the models improve. Five structural rules stay whatever the models can do (section 9): intent comes from a person, a named person answers, the author can't change what judges it, irreversible effects need a human, and compliance applies where it binds.

### What review is now

Review is no longer a person reading a diff. It is a system that produces justified confidence in a change, with a named person answerable for it. Machines do the routine reading, and checks the author can't edit carry correctness. Humans decide the rules, handle exceptions with a runbook, and own the outcome. Approving a change requires reading the code only in high-impact domains; anywhere else, reading is a choice.

**On whether humans have to read the code:**

- Anyone may, on any change.
- Not required to approve ordinary changes.
- Required in high-impact domains, with named questions.
- Required for a random sample of changes that merged without a human, after they merge, as an audit.
- Owners must still understand their domain well enough to explain it without an agent.

## 1. Drift: humans own the shape of the system, but not by reading diffs

**Stance.** Protecting architecture and direction is the main thing review was doing for us. Reading every diff is the wrong tool for it: it does not scale with agent volume, and it misses slow drift because each diff looks fine alone. We protect the system's shape in three ways instead.

**How it works**

1. **Guides and sensors for every structural rule.** Each rule is stated as a principle for the agent (a guide) and backed by a check on the result (a sensor).
   - Where a rule can be checked mechanically, a check fails the change.
   - Where it can't, the agent reviewers (section 5) check for it on every change. They will catch some violations and miss others, so these principles also stay on the agenda of the whole-system review.
2. **A human decides on pattern-setting changes.** A new dependency, module boundary or interface, or a change to a structural rule, needs a human decision.
3. **A whole-system review by humans, triggered by events and not by the calendar.** It happens at whichever of these comes first:
   - a major change to the system;
   - the drift signal (such as complexity or duplication) crossing its threshold;
   - a set number of merged changes since the last review, as a backstop for drift the metrics don't see.

   Its findings become new guides and sensors. The triggers fire often in a greenfield project and less often as it matures.

**What this changes from the starting position**

- Alignment up front is necessary but not sufficient. Drift comes from changes that each match their intent.
- "A human is needed for major changes" is not enough alone, because drift is made of changes that each look minor.

**Why**

- Dex Horthy stopped reading agent-written code and found "it was easier to rebuild from scratch than it would be to repair everything that was wrong."
- Two Carnegie Mellon studies of open-source projects found complexity up about 40% and static-analysis warnings up 18–30% after agents were adopted. Measured on tools adopted in 2024–25.
- OpenAI's harness team: "What we don't yet know is how architectural coherence evolves over years in a fully agent-generated system."
- Rachel Laycock: "We need engineers to understand systems, not diffs."
- Birgitta Böckeler's harness model supplies the guides-and-sensors split.

**Known limits and open details**

- Nobody has measured that this combination works. Christoph Treude calls his version of it an untested hypothesis.
- The drift threshold and the merged-change count are set per project.
- The human decision on each pattern-setting change is a provisional rule. Section 9 says how a project may retire it.
- Pattern-setting changes are detected as section 3 describes: fixed rules where they can tell, typed classifier questions where they can't.

## 2. Proofs: a proof is a result the agent could not have produced by cheating

**Stance.** The agent delivers proofs that the work matches the intent. Human reading is not our correctness gate; checks the agent could not see or edit are. Correctness is still something the process must guarantee.

**How it works**

1. **A change to a test needs a human only if the test is held-out or protected.** Tests come in three kinds:
   - **Held-out checks** are kept where the agent can't see or edit them. A human reviews them when they are written and whenever they change.
   - **Protected checks** are the CI configuration, the check definitions, and any tests a domain owner has marked as protected. Changing them needs a human.
   - **Working tests** are everything else. The agent adds and changes them with the code, and no human is triggered. The reviewer panel checks them against the intent (section 5).
2. **What matters most gets held-out checks.** Which outcomes matter most is decided per project.
3. **Working tests are not proof on their own,** because the author can edit them. A class that merges without a human needs at least one check the author can't edit. The one exception is a project rated low-consequence, whose owner may accept weaker evidence on the record (section 9). Where a human approves a change without such a check, they confirm the main outcome themselves (section 4).
4. **Humans judge the checks, not each result.** A human approves what a class of change must prove. They have to look at an individual proof only when it is red, missing, or the change fits no class.
5. **The agent's own account is orientation, not evidence.** Its summary and decision log show where to look. Approval never rests on them.

**What this changes from the starting position**

- "Review is not about correctness" becomes "human reading is not our correctness gate; held-out checks are."
- "The human passes judgment on the proofs" becomes "the human decides what must be proven, once per class of change", so the human is not judging evidence at agent volume.

**Why**

- Agents game checks they can see or edit. Treude cites a model that passed 76% of deliberately contradictory tasks when it could edit the tests. In one benchmark, tests the agent could see overstated quality by 32 to 64 points against held-out tests.
- Anthropic's Claude Code team: "If a change can modify the check that judges it, the check is broken."
- People are poor judges of agent-produced evidence. Programmers judged incorrect generated assertions with 49% accuracy, as confidently as when they were right, and a weak explanation lowered accuracy while raising confidence. This is a finding about people, not models.
- Passing tests is not the same as acceptable. METR found about half of test-passing agent PRs would not be merged by maintainers. Measured on models up to late 2025, so the size of the gap may have changed.

**Known limits and open details**

- A check proves the change does what was specified, not that the specification was right.
- Nobody has published outcomes for this approach. StrongDM, its best-known practitioner, has not followed up on its own account.
- Which classes of change exist, what each must prove, and which tests are protected are set per project.

## 3. Triggers: a change skips human review because we trust the checks for its class, not because it looks low-risk

**Stance.** A human is involved by default, and the lane without a human is earned. "Needs a human" means a human decision; what that human looks at is covered in later sections.

**How it works**

1. **A human by default.** A change goes without one only if it fits a class the team authorised in advance, along with the checks that class must pass.
2. **The change sets the class.**
   - Fixed rules decide first and can't be overridden.
   - Where fixed rules can't tell, a separate classifier model answers narrow, typed questions about the change, and code combines the answers. A fast structured-output model suits this, for example a "System One" model such as TypeSafe's Jev.
   - An uncertain answer sends the change to a human.
   - The authoring agent's own label counts for nothing.
3. **Some changes always need a human,** whatever their class:
   - irreversible effects, judged by what the change does in the world and not by whether the commit can be reverted;
   - high-impact domains, listed per project;
   - pattern-setting changes, from section 1;
   - held-out and protected checks (section 2), agent permissions and these rules themselves;
   - cases where the agent can't converge or checks conflict.

   The second and third items are provisional rules, which a project may retire on its own evidence. The high-impact item is retired in two steps: the reading first, the human decision later (section 9).
4. **Every class states five things** before anything merges in it without a human. The project sets the values.
   - **What it allows:** the kinds of change that belong to it, and the outside sources its agents may read, such as official documentation.
   - **What it must never touch.** A fixed rule enforces this, not the classifier.
   - **What its check proves:** the outcome covered by the check the author can't edit. A change that adds behaviour the check doesn't cover falls outside the class. In a low-consequence project that accepts weaker evidence, the class says what it relies on instead.
   - **How large a change may be.** A larger change is split or goes to a human.
   - **How a bad merge is noticed and undone,** such as a staged rollout with monitoring or a tested revert.
5. **What comes from outside the team is not trusted.** A public issue, a web page or a support ticket can carry instructions that steer the agent.
   - If the agent read an outside source its class doesn't list, the change goes to a human. A project that can't record what its agents read treats any agent with access to outside content as having read it.
   - Every dependency upgrade passes fixed security checks, whatever its class. Adding a dependency is already a pattern-setting change (section 1).
   - Merging without a human removes a safeguard against stolen accounts, because nobody else has to see the change. The project's security controls must cover that before it opens a class.
6. **Classes widen on evidence.** A class is added when its checks are adequate, and narrowed if reverts or incidents in it rise.

**Why the classifier doesn't need to be perfect.** It is a signal, not a guarantee. Four things bound its mistakes: it can't override a fixed rule, including what the class must never touch; its doubts go to a human; a change it waves through must still pass the checks for its class; and a bad merge can be noticed and undone.

**What this changes from the starting position**

- The default flips from "proceed unless listed" to "ask unless authorised". The starting list survives as item 3.
- The set of things needing a human shrinks as the checks improve, which the team controls, and not only as the models improve.

**Why**

- Treude: a change's class must be decided "from the resulting change rather than the wording of the request or the agent's own classification."
- PagerDuty: "Any work not covered by an explicit policy continues to require human review."
- A pattern guide's three questions for any change: "what breaks if this is wrong, for whom, and how fast can you undo it?"
- Vanta uses language models only to classify each line of a change; fixed logic then decides, and any high-risk line sends the change to a human.
- Agent reviewers get worse as changes grow (section 5), which is why a class limits size.
- Anthropic's Claude Code team pairs its lighter review with feature flags, staged rollout and fast rollback.
- Meta's security rule for agents: one that handles untrusted input, can reach sensitive systems and can change state, all in one session that can't be split, "should not be permitted to operate autonomously and at a minimum requires supervision".
- In the Amazon Q extension compromise, an attacker used a badly scoped token to commit malicious code, and it shipped in a release.
- Anthropic's first risk classifier flagged too many safe changes, and it found that one global policy "does not work". Classifier accuracy depends on the model.

**Known limits and open details**

- Most changes need a human at the start of a project, until classes are authorised. Low-consequence work may open one wide class at once (section 9).
- Nobody has compared the two defaults on outcomes.
- The classifier has to be measured on the project's own history before it is trusted. The documentation page read for Jev gives no accuracy figures.
- The classifier reads a diff that the authoring agent wrote.
- A listed source can still carry hidden instructions. Listing narrows the risk; the class's exclusions and checks have to catch the rest.
- No measured outcomes were found for staged rollout as a substitute for review of agent-written code. It limits the damage of a miss; it does not prevent one.

## 4. High-risk code: reading the code to approve a change is optional, except in high-impact domains

**Stance.** Nobody has to read code to approve an ordinary change, and anyone may. In the high-impact domains a human must read the change itself, with named questions to answer. Whenever a human is pulled in, for this or any other trigger, a runbook sets the minimum: they answer its questions, and no open-ended review is expected of them.

**How it works**

1. **Ordinary changes:** no human has to read code to approve them. An approver who wants to read it can.
2. **High-impact domains:** a human must read the change itself, in addition to that domain's checks. The list of domains is set per project and kept short, or it recreates the bottleneck.
3. **The reading is directed.** The reader gets the named risks for that domain as questions, and the change must be small enough to read or it is split.
4. **The human reads first,** before seeing the agent reviewer's findings, so they don't anchor on them.

**The review runbook**

- It applies whenever a human is pulled in, under any trigger in section 3.
- It says why the change was flagged, taken from the trigger that fired.
- It lists the judgment calls that are the human's to make, each as a question with a decision to record.
- It holds a few questions, not a long checklist. They are the minimum; the human may read or check anything beyond them.
- When no check the author can't edit covers the main outcome, it asks one more question: what did you check yourself? The approver confirms that outcome in any way they choose, such as running it, trying the behaviour, or reading the code or the tests, and records which. This is the usual case at the start of a project.
- Standing questions for each high-impact domain are written by that domain's owner and protected in the same way as checks. Change-specific questions may be drafted by a separate agent, never by the authoring agent.
- It may need a different interface from the pull-request diff view: one built around the decisions, showing code where a question needs it or the human wants it.
- The recorded answers are the record of what the human actually judged.

**Why**

- The teams that cut human review furthest still read code here. Anthropic's Claude Code team requires two people on its top tier; Ankit Jain's team reads security, authentication and billing line by line; even the paper titled "The End of Code Review" keeps human oversight for security-critical paths.
- Checks cover only what was specified, and security failures are usually behaviour nobody wrote a requirement for.
- Directed reading works much better than open-ended reading. Asking reviewers to focus on security made them eight times more likely to detect a vulnerability; a checklist on top added nothing further. Measured on human-written code in 2022.
- Open-ended reading is unreliable: in one experiment, no reviewer of 30 found all seven planted vulnerabilities.
- Reviewers handed an AI review to start from looked where it pointed and found no more high-severity issues. Measured with a 2023–24 model.

**Known limits and open details**

- The case for a human reader here is not that humans catch more. It rests on the cost of a miss being highest, on a human's mistakes differing from an agent's, and on someone having to answer for this code.
- No study compares directed human reading of agent-written code with strong checks alone.
- This section is the most sensitive to model capability. End-2026 models may find more vulnerabilities than human readers, and there is no measurement either way.
- A runbook finds only what it asks about.
- What an approver checks for themselves is only as good as the check they choose. It is a minimum for changes without strong checks, not a replacement for held-out ones.
- The human reader in high-impact domains is a provisional rule. Section 9 says how a project may retire it. Retiring the reading does not retire the decision: two people still answer the runbook for each change.

## 5. Agent reviewers: a panel of sensors for the authoring agent

**Stance.** Agent review can stop a change, never approve one, and it doesn't get to grow one.

**Who reviews**

1. Every change gets at least two reviews. More are optional.
   - Each runs in a fresh session, not the one that wrote the change.
   - Each reviewer is at least as capable as the author.
   - At least one is a different model from the author where the team has one. Where it doesn't, the same model in a fresh session is enough, and the project records that.
2. Every part of the change gets both reviews. A larger change is reviewed in end-to-end slices, and one pass covers how the slices fit together. The tests that came with the change are reviewed against the intent like the rest of it.

**What happens to findings**

3. Findings go to the authoring agent. Anyone may read them, but no human has to check them except in the cases in items 5 and 6. A human who must read the change first (section 4) reads the findings after that.
4. Each finding is fixed, deferred or rejected against a bar the team wrote down. The bar is set per project.
   - **Fixed:** it departs from the intent, breaks a structural rule, raises a named risk for the domain, or deletes, skips or weakens a test without the intent calling for it.
   - **Deferred:** it is real but out of scope or unlikely. It is logged as follow-up and stays out of this change.
   - **Rejected:** with a recorded reason.
5. The author doesn't have the last word on a blocking finding. A session that did not write the change combines the findings, on a different model where the team has one. A blocking finding the author disputes goes back to the reviewer that raised it, and to a human if they still disagree.
6. In high-impact domains, deferrals and rejections appear in the human's runbook as judgment calls, after the human has read the change (section 4).

**What a review is worth**

7. A clean review is necessary, never sufficient. A change skips a human because its class's checks pass, not because the reviewers found nothing.
8. Rounds are capped, and a re-review looks only at what changed.
9. The panel is measured. Escaped defects become test cases for it, and so do deferred findings that later mattered.

**What this changes from current practice**

- Humans no longer have to review the agent's review.
- The session that wrote the change no longer combines the findings about it.
- Triage is recorded against a written bar. Deciding an edge case is unlikely enough to leave is accepting risk, so it is done against a bar the team set and not silently by the authoring agent.

**Why**

- More reviewers find more. In one experiment two reviews from the same model overlapped on 52% of findings, and reviews from different models on 37–46%. A same-model review plus a different-model review matched 56.7% of planted errors, against 42.7% for two same-model reviews. Single author, not peer reviewed.
- A weaker reviewer can make good code worse. In one experiment, a weaker model revising a stronger model's drafts lowered their pass rate from 91.4% to 82.8%; the reverse raised it from 71.6% to 89.7%. Competitive-programming tasks, one pair of models.
- Reviewer F1 falls with the size of the change: from 0.66 on diffs under 10 lines to 0.04 over 150 lines. Measured on mid-2026 models below the frontier, each given a single prompt without repository context, and mostly on planted bugs.
- Reviewers that try to find everything are noisy. One benchmark reports a "low signal-to-noise ratio", and an Anthropic PR went through more than fifty rounds of review and fixes before the team capped rounds at three.
- Models can endorse their own errors. Across eleven models, a model endorsed 31.7% of the behaviour-changing errors it had made, ranging from 0% on five models to 100% on one. One task type: modernising legacy Python 2 snippets.
- Reviewers given an AI review to start from looked where it pointed and found no more high-severity issues. Measured with a 2023–24 model; anchoring is a finding about people.
- Anthropic's Claude Code team: "An agent's approval never counts as a person's."

**Known limits and open details**

- Several models are not several independent opinions. In a study of LLMs reviewing research papers, models from different families made errors two to four times more correlated than human reviewers did. Models from the same vendor are probably the least independent.
- The case for a different model is not separated from the case for a stronger one. In the overlap experiment above, a top cross-model reviewer did no better than the same model reviewing in a fresh session, and the mixed pair did not significantly beat two reviews by the stronger cross-model reviewer. The author notes that model difference and reviewer capability were not separated.
- The risk from an author combining the findings on its own change is inferred. Nobody has measured one dismissing valid findings.
- A team with one model probably gets less from its second review: in the one experiment above the reviews overlapped more, and a model can endorse its own errors.
- There is no neutral benchmark of commercial agent reviewers, and nothing measures them on design fit or maintainability.

## 6. Sign-off: every change has a named human owner, and a sign-off states what that person actually did

**Stance.** A human answers for every change, whether or not a human read it. An approval is worth only what the approver knew, so a sign-off records what was done and nobody approves what they can't judge.

**How it works**

1. **Every change has an owner:** the person who launched the agent. They answer for what was asked for, for launching it, and for getting it undone or fixed if it goes wrong, whether or not anyone read it. For work no person launched, such as a scheduled job or a task another agent created, the owner is the person who set up that automation, or its current owner if it has been handed over.
2. **Every authorised class has an owner:** the owner of the domain it touches, or the harness owner when it spans several. They approve the class, as section 3 defines it, and its checks. They answer for whether that definition and those checks are good enough, and for whether the class stays open after a miss. When a bad change merges without a human, the change's owner acts first and the class owner then decides what happens to the class. On a small team they may be the same person.
3. **A sign-off is a record, not a click.** It states the class, the checks that passed, and, where a human was pulled in, who, why, and their runbook answers. A change that merged without a human says so.
4. **No ceremonial approvals.** Nobody approves what they lack the information to judge. A human who can't answer the runbook escalates.
5. **A second person where independence matters:** irreversible effects, high-impact domains, and changes to held-out or protected checks, rules or agent permissions. For other triggers, including pattern-setting changes, the owner may make the call, on the record. In a project rated low-consequence, the owner may also decide on an irreversible effect alone, on the record (section 9). In high-impact domains the second person is provisional and goes only when the human decision does (section 9). Section 9 also says what a solo owner does instead.
6. **Compliance comes first, per project.** A project checks which rules bind it, and agrees the control with its auditor, before opening a lane without a human.

Where a rule requires human approval of every change, the approval stays and rests on the runbook and the evidence, not on reading every line.

**What this changes from the starting position**

- Accountability was absent from the starting answers. It is now explicit, and split by what each person controls: the owner of a change answers for the change, and the owner of a class answers for the lane it merged through.
- Human sign-off on every change stops being the source of assurance. Where it remains, by default or by rule, it is informed by a runbook. Where it is dropped, ownership remains.
- This is the part of the position that does not shrink as models improve. Accountability rests on law, contracts and customers, not on capability.

**Why**

- No framework read accepts an agent's review as a required human approval. SLSA Source Level 4 requires two humans. PCI's standards body says AI may be "used to provide input to an approval decision" but should not give it. NIST's SSDF defines code review as "a person looks directly at the code". SOC 2 does not name the approver.
- The frameworks mostly require a human to approve and answer, not to read every line. NIST's definition is the exception, though the SSDF lets each organisation choose code review, automated code analysis, or both.
- Thoughtworks Technology Radar: an approval nobody can evaluate "functions as an accountability sink".
- Derek Neighbors: "Accountability without information is a rubber stamp."
- In the one independent company study, review load per reviewer doubled as volume rose. Substantive human reviews fell from about 39% to 21% of pull requests, while silent approvals held at about half; the median reviewer's silent approvals roughly doubled. Revert rates and post-merge fixes stayed flat; both are coarse measures of quality.
- A study of four agentic coding tools found the duty to verify is assigned to the user while "nothing records the duty discharged".
- Anthropic's Claude Code team: "A person is accountable for every change that ships, whoever typed it."

**Known limits and open details**

- No named audit firm has published a position on AI approvals. ISO 27001, SOX and the full PCI DSS text were not read at source.
- An owner is accountable in practice only if they can understand and change the outcome.

## 7. Understanding: the team understands the system, not every diff, and can show it

**Stance.** Ownership goes by domain. An owner understands their domain deeply enough to answer for it. Nobody needs to have read every change.

**How it works**

1. **Every domain has a named owner who can explain it without asking an agent.** That covers:
   - what the domain is for;
   - how it is shaped and which structural rules bind it;
   - what its checks prove and what they would miss;
   - its code, where the domain is high-impact.

   Outside the high-impact domains, the code itself is understood on demand. Two things cut across domains and have owners of their own: the overall architecture (how the domains fit together) and the harness (the rules, checks, classes of change and agent permissions).
2. **Understanding is tested, not assumed.** In the whole-system review, owners explain their domain. A domain nobody can explain is a finding.
3. **An agent's explanation is orientation, not understanding.** For high-impact code and for incidents, the owner checks the explanation against the code or its behaviour.
4. **Shared understanding gets its own mechanism.** Pattern decisions and runbook answers are shared with the team as they happen, and the whole-system review is a team activity.
5. **Skills are kept up deliberately.** People keep doing some hands-on work, especially those newer to the craft. How much is set per project.

**What this changes from the starting position**

- Nobody has to scan diffs to find the agent's decisions. They reach people through the runbook and the shared record.
- The alignment that review gave the team, which the starting answers named as the first thing to go wrong without review, now has an explicit replacement.

**Why**

- Simon Willison, on projects where he didn't review: "I no longer have a firm mental model of what they can do and how they work."
- Anthropic's internal study: "supervising Claude requires the very coding skills that may atrophy from AI overuse."
- In Anthropic's trial with 52 mostly junior engineers learning a new library, the AI-assisted group scored 50% on a follow-up quiz against 67%, with the largest gap on debugging. Measured with a chat assistant, not agents.
- Treude concedes that people who design checks must know how implementations fail, and that they learn this by implementing.
- Eran Kahana: "The risk is that when it fails, nobody will know why."
- Ankit Jain: "Automating review costs you surprisingly little in bug-catching. It costs you that conversation." From a sponsored post.
- Rachel Laycock: "We need engineers to understand systems, not diffs."

**Known limits and open details**

- The skill studies cover juniors and students using chat assistants. Nobody has followed experienced engineers using agents over time.
- Nobody has tested whether on-demand explanation is enough to supervise well, or how much hands-on work keeps the skill.
- On a small team one person owns several domains. The second person required for high-impact changes doubles as a second person who understands those domains.

## 8. Intent: nobody has to approve it up front; it travels with the change and is reviewed with it

**Stance.** Review starts when there is a change to review. How an owner briefs an agent is the owner's call, and no spec or plan has to be approved before the work. The intent is an input to review: agent reviewers judge every change against it, and a human judges the intent itself whenever one is pulled in.

**How it works**

1. **No upfront approval of specs or plans is required.** How an owner briefs an agent, and whether they talk to anyone first, is the owner's call. A project may add an upfront step, for example where owners are less experienced (per project).
2. **The intent travels with every change.** That means what the owner asked for and the guidance they gave, in the owner's own words and not the authoring agent's summary. Agent reviewers judge the change against it.
3. **When a human is pulled in, the intent and guidance are part of what they review.** The runbook asks first whether the right thing was asked for, and then where the change goes beyond or departs from it. This applies under every trigger in section 3.
4. **An intent miss found in review is fixed at its source:** the guides or the project context, and not only that change.

**What this changes from the starting position**

- "Mostly a context or instruction problem" is kept as item 4: the fix for a misread intent goes where the misreading came from.
- Moving review upstream is not adopted. The human's judgment of intent stays inside review, for the changes that need a human.

**Why**

- Checks show that a change does what was asked, not that the right thing was asked. Treude, quoting the testing literature on cases where automated techniques fall short: "the final source of test oracle information remains the human".
- Addy Osmani: "Intent, the goals and constraints and reasons, is the one input that still has to originate with a human".
- Upfront gates have not held up where they were tried. One Honeycomb team reviewed the plan and prompt for every change, then relaxed the rule. Ankit Jain retracted his spec-first proposal because up-front specs "have no feedback loop". From a sponsored post.
- Birgitta Böckeler, after trying three spec tools: the specs were "very verbose and tedious to review", and "I'd rather review code than all these markdown files." Tools and models as of October 2025.
- Uwe Friedrichsen on long agent plans: "We cannot blame the person for missing the error in the plan."

**Known limits and open details**

- Nobody has measured review of specs or plans as a replacement for review of code. Two weak studies exist. Adding a specification to the prompt cut violations of the rules it named from 148 to 23 and did nothing for security, which it had not named. A study of 88,052 pull requests found no fewer defects where a specification artefact was present, but it mostly measured links to tickets.
- A reviewer shown a finished, working change may find it harder to say the wrong thing was built. This is an inference, not a finding. It is why the runbook asks about the intent first.
- For a big change, a wrong direction is found after the work is done. The agent's work is cheap to redo; the owner's time steering it is not. An owner may raise a direction earlier by choice.
- How the owner's words are collected from a long session with many corrections is set per project.

## 9. Adaptation: a project changes the contents of the baseline, not its structural rules, and earns each step with its own evidence

**Stance.** No baseline fits every project. A project fills this one in, at a pace set by what a wrong change could do. It may always ask more of its humans than the baseline does; the rules below govern asking less. Some rules hold for any project and any model. Others hold on today's evidence, and a project can retire them on its own evidence. A software factory is a project that has retired them, so it is allowed once it has the evidence.

**Two kinds of rule**

- **Structural rules** hold for any project and any model:
  - intent comes from a person;
  - a named person answers for every change, and is able to;
  - the author can't change what judges it, so held-out and protected checks, agent permissions and the rules themselves change only with a human;
  - irreversible effects need a human;
  - compliance applies where it binds.
- **Provisional rules** hold on today's evidence:
  - a human reads high-impact code (section 4);
  - a human decides each high-impact change, with a second person (sections 3 and 6);
  - a human decides each pattern-setting change (section 1);
  - classes open narrowly, after a shadow period (item 4 below).

  The first two are retired in order, each on its own evidence. Evidence that the reading adds nothing does not show that the decision adds nothing. Once both are gone, a high-impact change needs an authorised class like any other, and the structural rules still apply to it.

  A project that wants to retire one first writes down the evidence that would retire it, measured on its own history. A project that retires one says so on the record. The baseline names what that evidence covers, and the project sets the numbers:

  1. **What only the human caught.** The verdicts of the checks and the agent reviewers are recorded before the human decides, then compared with the human's. A few known problems are planted, and removed before anything merges, because "the human found nothing" may mean they weren't looking.
  2. **What got past everyone.** Escaped defects, reverts and incidents in the area the rule covers.
  3. **How much is enough.** The number of changes and the period, set before counting starts.
  4. **What brings the rule back.** The event that reinstates it, named in advance.

**How a project adapts**

1. **Consequence sets the pace.** The project's owner rates the project with three questions, on the record: what breaks if this is wrong, for whom, and how fast can it be undone? On a larger project the harness owner does this.
   - For low-consequence work, the owner may open one wide class on day one, skip the shadow period and accept weaker evidence than a check the author can't edit. No other project may accept it.
   - They may decide on an irreversible effect without a second person, on the record. The human decision itself stays.
   - If they would rebuild the code rather than repair it, they may also drop the pattern-setting trigger.
   - The rating is revisited when the project gains users, production access or dependents. If it rises, these allowances end: irreversible effects need a second person, and each class gets a check the author can't edit, or its changes go to a human.
   - "Internal" is not a rating. Deploy tooling, CI and anything holding production credentials are internal and high-consequence.
2. **The starting point is a human on every change.** That is already the baseline's default, so adoption needs no switch-over. A project that builds none of the machinery is still inside the position.
3. **First make the existing sign-off informed.** Owners, domains, the high-impact list and the runbook come first. This improves review without removing a human from anything. Until the project has checks the author can't edit, approvers confirm the main outcome themselves (section 4).
4. **Measure in shadow, then open one narrow class at a time.** The project's current revert and escaped-defect rates are measured first, so there is something to compare with. The classifier, the reviewer panel and each proposed class run with their verdicts recorded while humans still decide. A new class needs its own shadow evidence, not the success of earlier classes.
5. **Decide in advance what closes a class.** Each class has a written tripwire, such as a revert, an incident or an escaped defect. A human also re-reviews a random sample of no-human merges after they merge. This is an audit, not an approval.
6. **Anyone may ask for a human on any change,** without giving a reason.
7. **The harness owner keeps the project's version, and it is revisited at the whole-system review.** Adaptation is not a one-off, and it needs no new meeting.
8. **Newer engineers and solo owners have defaults,** which a project may change.
   - **Newer engineers:** an experienced person goes through their runbook answers with them, until the domain owner says they can work alone. They also keep writing and reading some code themselves.
   - **Solo owners:** where a second person is required (section 6), they ask someone outside the project. If nobody is available, they wait before approving, look again with fresh eyes, and record that there was no second person. This does not meet a compliance rule that requires two people.

**What this changes from the starting position**

- The starting view was that every baseline must be adapted. That is kept, with two limits: the structural rules are not adaptable, and each step away from a human is earned with the project's own evidence.
- A team that signs off every change today is at the baseline's starting point. It has not failed to adopt the position.

**Why**

- One policy for everything fails. Anthropic found that "Cross-cutting risk classification does not work" as a single global policy, and lets teams override it.
- Other teams' numbers don't transfer. Vanta reports a revert rate under 0.2% and says itself that this reflects narrow scope: its approach "intentionally excludes most changes to product behavior." It ran in shadow mode before rollout.
- Teams that opened a lane without a human started small. Intercom ran a 100-change pilot and engaged its auditor before scaling.
- People want the option of a human. Intercom lets any engineer request one, and Anthropic's engineers kept requesting human review after it stopped being required.
- Outcome numbers arrive late. One pattern guide says revert and incident rates "tell you the scheme is failing after it has failed", which is why the evidence for retiring a rule starts with what only the human caught. Anthropic: "We don't yet have circuit breakers that tighten approval when those numbers move; engineers here want them before more code moves to zero-human merges."
- Consequence matters, not the label "internal". Intercom says most of its largest outages were not caused by product code changes. The Amazon Q extension compromise came through a token in a build configuration. Anthropic's lowest tier includes internal-only features, and still requires automated review and security checks, with a person on every CI workflow file.
- The factories that exist keep at least some structural rules. StrongDM holds its scenarios where the coding agents can't see them, because the agents gamed the tests. OpenAI's harness team keeps a human-approved smoke test before release. Neither account says whether the other structural rules hold.
- The evidence for going further is thin. StrongDM has published no follow-up. OpenAI's was a greenfield internal product, and the team says the agents' end-to-end autonomy there "should not be assumed to generalize without similar investment—at least, not yet". Dex Horthy tried it and found "it was easier to rebuild from scratch than it would be to repair everything that was wrong."
- Wang and Liu: "execution grants no acceptance authority". A theory paper; only the abstract was read.

**Known limits and open details**

- Every account of a rollout comes from the organisation that built the system. Nobody has compared rollout methods.
- Nobody has tested what evidence is enough to retire a provisional rule. The baseline names what to measure; the numbers are set per project and are a judgment.
- The defaults for newer engineers and solo owners are untested. No study of either was found.
- Whether one owner can really answer for a factory's output is untested. The limit in section 6, that an owner must be able to understand and change the outcome, applies with most force there.
- The random sample has humans reading ordinary code, which section 4 otherwise leaves optional. It is kept because it can show what the checks miss before an incident does.

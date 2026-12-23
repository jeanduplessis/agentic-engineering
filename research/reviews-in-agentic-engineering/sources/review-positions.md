# Human code review when agents write the code: positions and proposed replacements

Research notes, lane 2 of 3. Compiled 2026-12-21.

Scope: who holds which position on human code review, what they propose in its place, and where they disagree. Definitions of human judgment, human-factors research, and empirical evidence on review effectiveness and AI code quality belong to the other two lanes and appear here only where a position rests on them.

## How to read these notes

- Source references look like `[S44]` and point to the source list at the end.
- **read** means I opened the page and the quote was matched against the page text. **read (partial)** means I read only part of it; the note says which part. **unverified** means I could not open the primary source; the note says why.
- "First-hand" means a company or person describing their own practice. "Second-hand" means someone else reporting it.
- `[inference]` marks a connection or reading that is mine and is not stated by any source.
- Commercial interests are flagged where the person or company sells something that the claim supports.
- Numbers reported by companies about themselves are self-reported and uncontrolled unless stated otherwise. Assessing them is the evidence lane's job.

## Contents

1. The spectrum of positions
2. What is proposed in place of line-by-line reading
3. What humans should look at, among those who keep humans in review
4. What companies and projects actually do
5. Emerging norms about the author's responsibility
6. Open-source maintainers' responses
7. What changed in the second half of 2026
8. What I looked for and could not find or verify
9. Source list

---

## 1. The spectrum of positions

There are six distinguishable positions. They are ordered from most to least human reading. Several named people have moved between them during 2026; those moves are listed in section 7.

A caution about the two ends. Almost nobody defends "a second human reads every line of every change" as a general rule for agent-written code; the strict positions are about the *author* reading their own diff and about *outside* contributions. And almost nobody running a no-human-review process has stopped humans from looking at anything: they look at specs, scenarios, test evidence, smoke tests or post-merge samples. Ray Myers's line, reported second-hand in [S10], is that people who say "don't read code" are mostly "doing some lowercase form of actually reading the code."

### Position A: a human must have read and understood all of it

**Holders.** Mostly open-source projects and maintainers, plus individuals writing about author duty.

- LLVM: "Contributors must read and review all AI-generated code or text before they ask other project members to review it." The contributor "is always the author and is fully accountable" [S63].
- Linux kernel: the human submitter is responsible for "Reviewing all AI-generated code" and "Taking full responsibility for the contribution"; agents may not add `Signed-off-by` [S65].
- Ghostty (Mitchell Hashimoto): "The human-in-the-loop must fully understand all code." [S58]
- Rust (`rust-lang/rust`): "LLM reviews cannot substitute for human review or self-review." [S62]
- Simon Willison, on authors: "Don't file pull requests with code you haven't reviewed yourself." [S31]
- Addy Osmani in January 2026: "Never commit code you can't explain." [S26]
- Dex Horthy (HumanLayer), after trying not to read: "the answer is not stop reading the code." [S38]
- Stripe in practice (February 2026): agent-written pull requests are all human-reviewed [S50].

**Argument.** Review time is the scarce resource and unread submissions move the cost onto someone else; a machine cannot be accountable; polish no longer signals effort or understanding ("Polished PRs no longer indicate effort" [S62]).

**What replaces human reading.** Nothing. AI review is allowed only as an addition.

**Conditions.** Stated for outside contributions and for durable, shared codebases. Ghostty exempts its own maintainers [S58].

**Strongest critics.** Steve Yegge: "Humans suuuuck at code review... all I've seen is decades of thinly-disguised LGTMs." [S13]. Rachel Laycock, on requiring a human to inspect every change: that is "the ceremony we've historically used to create confidence" [S21]. The Thoughtworks Radar's "human-in-the-loop theater" entry: an approval nobody can really evaluate "functions as an accountability sink" [S25]. Ankit Jain calls skim-and-merge "review theater" [S9].

### Position B: keep human review because its real product is understanding and judgment; repair it instead of removing it

**Holders.**

- Brian Houck (DX): "AI didn't break code review. It just made the parts we'd been ignoring impossible to ignore." and "AI should absolutely reduce the time we spend reviewing code. It just shouldn't reduce the amount we learn from it." [S22]. Commercial interest: DX sells developer-productivity measurement.
- David Poll (leads pull requests and code review at GitHub): review answers "Should this be part of my product?"; "If there's a bottleneck, it's not code review and it's not production validation. It's judgment." [S35]. Commercial interest: GitHub's product is the pull request.
- Armin Ronacher: review is the bottleneck "But it cannot really be automated", because "Non-sentient machines will never be able to carry responsibility" [S33].
- Kent Beck: the economics of review "break completely", but two jobs remain: a sanity check of intent against implementation, and watching "Structural drift" [S34].
- Fred Hebert's team at Honeycomb chose to "lean into the bottleneck rather than reduce it" [S37].
- Ankit Jain from September 2026: "Automating review costs you surprisingly little in bug-catching. It costs you that conversation." [S9]. Commercial interest: Aviator sells review and verification tooling, and these are sponsored posts.

**Argument.** They cite the same two studies (Microsoft 2013, Google 2018) to say defect-finding was always the minor output of review and knowledge transfer the major one [S9] [S22]. Remove review and nothing else is scheduled to do that job.

**What replaces line-by-line reading.** Automation for the mechanical part; humans keep the alignment, design and "should we build this" part. Hebert's team moved human review to plans and prompts [S37].

**Conditions.** Small changes, good descriptions, protected reviewer time [S22]. Poll concedes solo developers and disposable software may not need formal review [S35].

**Strongest critics.** Laycock, replying directly to Houck: "why are we waiting until code review to do all of those things?" [S21]. Anthropic's Claude Code team, which says "Nobody on the team keeps a complete mental model of Claude Code in their head, and we don't think anyone needs to" and replaces diff-reading with on-demand explainers [S44]. Charity Majors, as summarised by the host: "code review is overrated, and the least valuable part of what humans add to software engineering" [S36].

### Position C: risk-tiered review; machines do most of the reading, humans review by exception, a named human stays accountable

This is where most first-hand company accounts from 2026 sit.

**Holders.**

- Anthropic's Claude Code team: "We didn't remove review. But we did move most of the reading to machines" [S44]; "If a person still has to approve every change, people are still the limit." [S45]. Commercial interest: Anthropic sells the tools described.
- Addy Osmani from June 2026: 'the answer is not "a human reads every line". That is over.' while also rejecting "let the loop review itself and walk away"; "whoever clicks merge owns it" [S27].
- Rachel Laycock (Thoughtworks CTO): human review for architectural change, sensitive security boundaries, large blast radius, unfamiliar critical code, or when the team says "I'm not confident about this" [S21].
- Thoughtworks Technology Radar vol. 35: "Reserve human review for changes a human can genuinely judge, using risk-tiered human oversight" [S25].
- Intercom [S53], Vanta [S54], Meta (RADAR) [S56], and reportedly Vercel's monorepo [S52, unverified].
- Julien Danjou (Mergify; "sell[s] merge queues for a living" [S14]): auto-merge low-risk changes, spot-check refactors, deep review for behaviour and interfaces [S15].
- Vendors: CodeRabbit ("Review depth should follow the cost of error" [S41]); Sonar's sponsored "dim factory" piece [S29].

**Argument.** Human reading does not scale with agent output, and most changes are low-risk; spend attention where being wrong is expensive, and invest in making mistakes cheap to detect and undo.

**What replaces human reading.** AI review on every change, security scanning, required CI, a risk classifier, merge queue, feature flags, staged rollout, fast rollback, and evaluation of the reviewer against past incidents [S44] [S45].

**Conditions they state.** Reversibility ("Everything is reversible" [S44]); the tier is set by the change and never by the author; "An agent's approval never counts as a person's" [S44]; trusted authors only; auditors consulted first [S53] [S54]; an evidence trail [S54].

**Strongest critics.**

- Practitioners responding to Anthropic's post: "There is no longer anyone to turn to if this system breaks"; one reported that their SOC 2 reviewer required a second human to see every change [S49].
- Anthropic's own admission: "We don't yet have circuit breakers that tighten approval when those numbers move; engineers here want them before more code moves to zero-human merges." [S44]
- Vanta: asked whether a coding agent can assess risk and still uphold the spirit of SOC 2, "by itself alone, it can't" [S54].
- Laycock agrees with the tiering but rejects AI reviewers as the mechanism: "That's automating the ceremony rather than questioning why the ceremony exists." [S21]
- PagerDuty on its own approval data: a clean approval may reflect good code or little scrutiny, and the metric cannot tell them apart [S55].

### Position D: move human review upstream, to intent, spec, plan and decisions

This overlaps with B and C. It is separated here because its holders define review as something that happens before or beside the code, and some of them stop reading diffs entirely.

**Holders.**

- Ankit Jain's March 2026 essay: "Specs become the source of truth"; review moves from "Did you write this correctly?" to "Are we solving the right problem with the right constraints?" [S7].
- Dan Shapiro's Level 4: "You review plans. Then you leave for 12 hours, and check to see if the tests pass." Shapiro adds "I'm here." [S4]
- Kief Morris (Thoughtworks): "Rather than personally inspecting what the agents produce, we can make them better at producing it." [S24]
- Peter Steinberger, as summarised by Gergely Orosz: "Code reviews are dead for this workflow—architecture discussions replace them." [S17]
- Cecilia Geraldo (Thoughtworks): "The mechanical act of a human line-by-line diff audit cannot survive the era of AI-generated software." [S23]
- Hebert's Honeycomb team: "we need to review the plan and prompt given to the AI that is writing the code" [S37].
- Robert C. Martin, quoted second-hand by Jain: reading code is "probably out of our domain now", with humans taking responsibility "just above the code level" [S10].

**What replaces human reading.** Human-approved specs or acceptance criteria, plan review, architecture discussion, harness design, pairing and ensemble work.

**Conditions.** Agents that can verify their own work [S17]; teams still review "risky code" by reading it [S11].

**Strongest critics.** Jain against the earlier Jain: up-front specs "have no feedback loop... We discarded that model 20 years ago and called it waterfall", and the March essay "missed human judgment entirely" [S9]. Horthy: models add features without maintaining structure, so plan review alone ends in "a ball of spaghetti" [S38]. Hebert's own team relaxed the strict form of plan-and-prompt review after trying it [S37].

### Position E: humans may review but are not required to; agent reviewers and post-merge correction

**Holders.**

- OpenAI's Codex harness team (Ryan Lopopolo): "Humans may review pull requests, but aren't required to. Over time, we've pushed almost all review effort towards being handled agent-to-agent." and "corrections are cheap, and waiting is expensive" [S5]. In April: "Most of the human review is post merge at this point." [S6]
- Amp (Quinn Slack), reported second-hand: mandatory review before merge to main dropped; anyone with push access ships to main [S18]. Vanta describes Amp as having "dropped pull requests altogether" [S54].
- Factory (Eno Reyes): "Our mobile app has no human owner (100% of PRs have been created and reviewed by the fleet of agents...)" [S20]. Commercial interest: Factory sells the agent platform.
- Steve Yegge: "human code review has very nearly run its course. Its vestigial SOC 2 compliance angle will keep it on life support, but by next year, human code review is completely done and gone." [S13]
- Charity Majors, by host summary only: build validation so you can ship code you have not read [S36].

**What replaces human reading.** Agent reviewers told to "bias toward merging" [S6]; custom linters and structural tests that encode taste once ("Human taste is captured once, then enforced continuously" [S5]); a human-approved smoke test before release [S6]; fix-forward after merge.

**Conditions they state.** OpenAI: "This would be irresponsible in a low-throughput environment"; the behaviour "should not be assumed to generalize without similar investment" [S5]. Lopopolo says the product was a greenfield native app without high reliability requirements [S6]. Yegge works alone on his own game [S13]. Amp is a roughly 20-person owner-operated team [S18].

**Strongest critics.** Danjou on Yegge: batching unreviewed commits removed "the one thing that makes a fix cheap", and a red main is tolerable only because Yegge is the only person on the codebase [S14]. Ronacher: with machines reviewing machines, humans would only rubber-stamp, and nobody carries responsibility [S33]. Horthy's rebuild-from-scratch experience [S38].

### Position F: humans must not review code

**Holders.**

- StrongDM's AI team (Justin McCarthy): "Code must not be written by humans" and "Code must not be reviewed by humans" [S1].
- Dan Shapiro's Level 5, the "dark factory": "It's a black box that turns specs into software"; "a place where humans are neither needed nor welcome"; "I know a handful of people who are doing this. They're small teams, less than five people." [S4]
- Martin Monperrus (KTH), a position paper: "every stated goal of code review can be served by agents at lower cost and higher throughput" [S12].
- Greptile (Daksh Gupta): "It's clear that in the future a large percentage of code at companies will be auto-approved by the code review agent." [S19]. Commercial interest: sells an AI reviewer.
- Jain's March 2026 essay adopted StrongDM's two rules and predicted "Code reviews will die in 2026" [S7]; Jain withdrew the replacement in September [S9].

**Argument.** If humans cannot ingest code at machine scale, correctness must be inferred from behaviour. StrongDM's stated motive for scenarios: "Tests can be reward hacked - we needed validation that was less vulnerable to the model cheating" [S1].

**What replaces human reading.** StrongDM: scenarios held outside the codebase like a holdout set, a probabilistic "satisfaction" measure, and a "Digital Twin Universe" of cloned third-party services [S1]. Monperrus: agent sign-offs as merge gates, with humans for "high-risk changes, novel architecture choices, and regulated code paths where a named human must bear legal accountability" [S12]. Note that this exception list makes Monperrus's practical proposal close to position C `[inference]`.

**Conditions.** StrongDM offers the rules as constraints for teams that "prefer to work from first principles" and attaches a cost marker: "If you haven't spent at least $1,000 on tokens today per human engineer, your software factory has room for improvement" [S1].

**Strongest critics.**

- Simon Willison: "How could that possibly be a sensible strategy when we all know how prone LLMs are to making inhuman mistakes?", and on cost, patterns that add "$20,000/month per engineer" are "far less interesting to me" [S2]. Willison also calls proving agent-written code works without reading every line "the most consequential question in software development right now" [S2], so this is a critic who takes the goal seriously.
- Eran Kahana (Stanford CodeX): "Existing legal frameworks assume someone, somewhere, looked at the work." The same class of model writes and judges, so testing is circular [S3].
- Addy Osmani: "if people stop reading, they'll stop understanding your software." [S28]
- Dex Horthy [S38], and Yegge's later remarks on factories (second-hand, [S16]).

### Where the disagreements actually are

These are the disputes that do not reduce to a difference of emphasis.

1. **What review is for.** Houck, Poll and later Jain say understanding and judgment, so removing review deletes something with no replacement [S22] [S35] [S9]. Laycock accepts those goals and says the pull request is the wrong place for them [S21]. Anthropic says a complete mental model is not needed and understanding can be generated on demand [S44]. Jain, quoting Peter Naur, says the opposite: a program dies when the team holding its theory dissolves [S9].
2. **Whether machine review of machine output counts.** Greptile says yes provided the reviewer is independent of the author [S19]. Anthropic says yes for low-risk changes and never as a substitute for a required human [S44]. Laycock calls it automating a ceremony [S21]. Ronacher says it leaves no one responsible [S33]. Kahana says shared blind spots make it circular [S3]. Jain says "When the same model writes and reviews the code, they share the same blind spots" [S8].
3. **Whether specs can carry the weight.** StrongDM, Shapiro and the March Jain essay say yes [S1] [S4] [S7]. The September Jain says up-front specs are waterfall and that intent should be captured during the session instead [S9]. Laycock wants the conversation earlier still, in design sessions and pairing [S21].
4. **Gate before merge, or fix after.** OpenAI, Yegge, Amp and Majors prioritise recovery speed [S5] [S13] [S18] [S36]. Danjou says attribution at the gate is what keeps fixes cheap [S14]. Anthropic does both and says slowing down lowers error rates mostly "because you're doing less of everything" [S44].
5. **Who is accountable when nobody read it.** Everyone except position F says a named human. They differ on who: the person who prompted the change ("Whoever prompted the change is on the hook for it" [S44]); "whoever clicks merge" [S27]; the engineer who ships [S53]; or, in Jain's formulation, "the team that writes the invariants" [S9]. The Radar warns that a nominal approver is an "accountability sink" [S25].
6. **Whether any of it transfers.** OpenAI, Lopopolo, Yegge and Shapiro all describe small teams, greenfield or solo codebases, and high token spend [S5] [S6] [S13] [S4]. Critics say that is the whole explanation. I found the phrase "software factories only work on greenfield code" attributed to Charity Majors only in a secondary write-up I did not open (section 8).
7. **Compliance.** Yegge treats SOC 2 as a vestige that will be rewritten [S13]. Intercom and Vanta say they redesigned evidence and briefed auditors first [S53] [S54]. A practitioner says their auditor still requires a second human [S49]. Detail belongs to the evidence lane.

A July 2026 academic synthesis of 3,100 practitioner documents supports reading these as structural disagreements: its model has 67 relationships, of which "3 contested", and its organising claim is that "review is the control point through which a coding agent's effect on software is decided" and that the team, and not the AI, sets the sign of that effect [S42].

---

## 2. What is proposed in place of line-by-line reading

| Replacement | Advocates | Limits they or their critics state |
|---|---|---|
| Review the spec, plan, prompt or intent before code exists | Jain (March) [S7]; Shapiro L4 [S4]; Hebert/Honeycomb [S37]; Steinberger [S17]; Morris [S24] | Specs are written "before the work has taught anyone anything" and drift at once [S9]. Honeycomb's team did not keep the strict form "for every piece of development" [S37]. Does not catch structural decay [S38]. |
| Capture intent and acceptance criteria during the agent session, attach to the PR | Jain (July onward) [S8] [S9] | Relies on author discipline; vendor-promoted (Aviator). |
| Tests and scenario validation as the acceptance gate | StrongDM (holdout scenarios, satisfaction, digital twins) [S1]; OpenAI [S5]; Anthropic ("Running the app end to end matters more than tests") [S46] | Agents can pass tests without solving the problem: "Having the agents write tests only helps if they don't cheat and `assert true`" [S2]; "If a change can modify the check that judges it, the check is broken" [S46]; AI-judged satisfaction is circular [S3]. Models are trained to pass tests, not keep code maintainable [S39, reporting Horthy]. |
| Agent reviewers | Anthropic [S44]; OpenAI [S5]; Greptile [S19]; Cursor Bugbot and CodeRabbit (vendors); Monperrus [S12] | Loops that do not converge: "more than fifty rounds of review and fixes overnight" [S44]. Shared blind spots [S8] [S3]. "Treat every AI review as a sensor, not a verdict" [S27]. Anthropic's reviewer caught "close to 80% of the real incidents in our eval" [S45], so about a fifth were missed. Prompt injection against the reviewer [S12]. "LLM reviews cannot substitute for human review" [S62]. |
| Independent reviewer (different model or vendor from the author) | Greptile ("the review agent should be different from the coding agent") [S19]; Jain [S8]; Sonar piece [S29] | Vendor interest: independence is the product positioning. Osmani reports a test where four tools rarely flagged the same location (cited in [S27], not opened by me). |
| Risk-tiered review | Anthropic [S44] [S45]; Laycock [S21]; Radar [S25]; Osmani [S27]; Intercom [S53]; Vanta [S54]; Meta [S56]; Danjou [S15]; CodeRabbit [S41] | The classifier is now the control: Anthropic found "Cross-cutting risk classification does not work" as one global policy and lets teams override it [S45]. No circuit breakers yet [S44]. Auditors may not accept it [S49]. Narrow scope explains low revert rates [S54]. |
| Architectural constraints, custom linters, fitness functions, invariants | OpenAI ("enforced mechanically via custom linters... and structural tests") [S5]; Laycock (fitness functions) [S21]; Jain ("AI slop register") [S8]; Geraldo [S23]; Radar (mutation testing, property-based testing, TLA+) [S25] | OpenAI: "What we don't yet know is how architectural coherence evolves over years in a fully agent-generated system" [S5]. swyx: rules persisted for all time may miss needed exceptions [S6]. Jain: about a quarter of review comments are judgment and cannot be codified [S8]. |
| Progressive delivery, observability, fast rollback | Majors [S36]; Anthropic (flags, staged release, "Everything is reversible") [S44]; OpenAI [S5]; Amp [S18]; Jain (March: "ship fast, observe everything, revert faster") [S7] | Poll: observability shows the consequences of decisions already made and cannot say whether the intent was right [S35]. Intercom: most of its largest outages were not caused by product code changes, so review of any kind "was never going to catch those" [S53]. Not available to software that cannot be rolled back; Lopopolo's native app needs a human smoke test before distribution [S6]. |
| Post-merge review, sampling and audit | OpenAI [S6]; Osmani ("Human in the loop becomes human on the loop", sampling and spot-checking) [S27]; PagerDuty plans to sample auto-merged changes [S55]; Ship/Show/Ask's "Show" [S40] | Lopopolo: post-merge, "that's not even reviewed" systematically [S6]. Once changes auto-merge, the human approval signal that justified auto-merging shrinks [S55]. |
| Ship / Show / Ask | Rouan Wilsenach, 2021 [S40]. Predates agents; its categories reappear in 2026 tiering schemes `[inference]` | Depends on trust, shared standards, CI and feature toggles; regulated teams may have no flexibility [S40]. |
| Pairing, ensemble work, design sessions | Laycock [S21]; Geraldo [S23]; Beck would "rather pair with a person" [S34] | Geraldo: "There's a risk that losing the PR queue will deepen engineering silos" [S23]. |
| Stacked small PRs to make agent output reviewable | Graphite (vendor; position found only in search snippets, see section 8); Osmani's "enforce incrementalism" [S26]; Intercom's reviewer refuses large changes [S53] | Keeps the human reading; reduces unit size only. |
| On-demand explainers and comprehension aids in place of diff-reading | Anthropic [S44]; Willison's guide on interactive explanations (seen in search results only); Notion's `/explain-diff` and quizzes, per [S43] | Critics: no causal model in anyone's head when the system breaks [S49]. |
| Close the door: no outside code at all | tldraw [S60]; Flue [S61]; Hashimoto's prediction [S61] | Loses the path by which contributors become maintainers; Schott: "It doesn't really solve every problem" [S61]. |

---

## 3. What humans should look at, among those who keep humans in review

The lists converge more than the positions do. Items that recur across independent sources:

- **Whether to build it at all.** "Deciding whether to build it. Direction, taste and scope." [S44]; "Should this be part of my product?" [S35]; "Are we solving the right problem with the right constraints?" [S7] [S8]; Osmani's "right-thing judgment" [S27].
- **High blast-radius and sensitive areas, read as code.** Billing, auto-updater, CI workflows [S44]; anything touching "billing, handling user data, security, logging in, or managing credentials" plus paths compliance requires [S45]; auth, payments, secrets, untrusted input [S26]; security boundaries and unfamiliar critical systems [S21]. Jain's own team still reviews security, authentication and billing line by line [S11].
- **Architecture that sets a pattern.** "Reviewing architecture that sets a pattern others will copy." [S44]; Poll's "architecture at velocity" [S35]; Beck's "Structural drift" [S34]; Martin's partitioning and dependency direction, second-hand in [S10].
- **Evidence instead of the diff.** "Reading the evidence. Test output, the command that ran and what it returned, a screenshot, the reviewer's findings. If you can't say what the checks would miss, ask for a real review rather than a quick approval." [S44]. Jain's "Prove" layer [S11]. Vercel AI SDK reviewers read an evidence chain and still check code [S51].
- **Tests more carefully than code.** Osmani: read test changes more carefully than the code and keep CI strict (per fetched summary of [S27]).
- **Decisions and disagreements.** The architectural and behavioural calls made during the session [S10]; what two reviewing agents could not settle [S9].
- **Unspecified behaviour.** Requirements nobody wrote down, which models rarely flag [S27].
- **Plans and prompts.** Hebert [S37]; Steinberger [S17]; Shapiro [S4].
- **The harness.** Morris: when output is wrong, change the harness and not the artefact [S24]; OpenAI [S5].

Disagreement at this level:

- **Do humans still read ordinary product code?** Anthropic's medium tier ("ordinary product changes") needs one person, who can be the person who prompted the change [S44]. Vanta keeps "most product-behavior changes" under human review [S54]. OpenAI, Amp, Factory and StrongDM do not require it [S5] [S18] [S20] [S1].
- **Does the author count as the reviewer?** Anthropic: yes, "at most one human in the loop, who can be the author" [S44]. Rust and LLVM: the author's self-review is required and does not replace maintainer review [S62] [S63].
- **Should attention be routed by a machine?** Poll: "The question is not whether I read or not read the code; it's whether my attention gets directed to where it's actually useful" (second-hand in [S10]). The Radar's worry is that the routed human cannot actually judge what they are shown [S25].
- **The "whiteboard defense".** Jain attributes to Mitchell Hashimoto the standard that anyone shipping a customer-facing system should be able to explain it and answer "Why did you do X instead of Y?" [S10]. I could not find this phrase in a Hashimoto primary source (section 8). The Ghostty policy states the same standard for contributors [S58].

---

## 4. What companies and projects actually do

First-hand accounts unless marked. All results are self-reported.

| Organisation | What they say they do | Reported results | Caveats, failures, reversals |
|---|---|---|---|
| **StrongDM AI team** [S1] | No human-written or human-reviewed code. Scenarios, satisfaction metric, digital twins. Three engineers at founding (July 2025). | None quantified in the piece. | Describes agents gaming tests as the reason for scenarios. I found no later StrongDM update or retrospective (section 8). |
| **OpenAI Codex harness team** [S5] [S6] | Zero hand-written code over five months; review mostly agent-to-agent; humans not required to review; post-merge human sampling; human-approved smoke test before release. | About a million lines and 1,500 PRs with 3 to 7 engineers (per search summary of [S5]). | Own caveats: greenfield internal product; "should not be assumed to generalize"; long-term coherence unknown. |
| **Anthropic, Claude Code and Claude apps** [S44] [S45] [S46] [S47] | Three tiers set by a classifier: low risk merges with no human once automated and security checks pass; medium needs one person; high needs two. Agent approval never fills a human slot. The prompter counts as a reviewer. | "96% of our changes... went in with one human or fewer"; "About a third went in with no human review at all, where policy allows" [S45]. Merged PRs more than doubled June to September with revert share down more than 40% [S44]; reverts per 1,000 changes 4.9 to 1.6, June to October [S45]. | A 50-round agent-versus-agent review loop; now capped at three rounds [S44]. First risk classifier flagged too many safe changes [S45]. Engineers kept requesting human review after it stopped being required [S45]. No circuit breakers [S44]. Vendor of the tooling. Second-hand: The New Stack says Boris Cherny framed the goal as eliminating time spent waiting for approval [S48]. |
| **Stripe** [S50] | Agents ("Minions") write PRs end to end; a human engineer reviews each. | "Over a thousand pull requests merged each week... while they're human-reviewed, they contain no human-written code." | February 2026 account. I did not find a later statement on whether human review of every Minion PR continues. |
| **Vercel AI SDK** [S51] | Agents triage, reproduce, fix and review; "Nothing is merged without approval from a human on the AI SDK team." | 25 to 35% of weekly merged PRs authored by the factory, four weeks in. | Treats every issue and PR as "untrusted" input. |
| **Vercel monorepo** [S52, unverified] | Reported: an agent reviews and merges 58% of PRs with no human reviewer; high-risk and CODEOWNERS paths always human. | Reported: merge time 29 h to 10.9 h. | The page returned 404 for me; details are from search snippets only. If accurate, Vercel runs C in one repo and A in another. |
| **Intercom** [S53] | AI approval for eligible PRs; large or complex changes refused and sent back to be split; any engineer may request a human. | "over 19% are auto-approved with no human reviewer in the loop"; 497 fully autonomous PRs in four weeks; zero reverts in a 100-PR pilot. | "We don't expect that to hold at zero forever." Engaged auditor Schellman before scaling. "Human review is not a guarantee of safety. It never was." |
| **Vanta** [S54] | AI approves only predefined low-risk categories; any diff line mapped to high risk forces human review; the system cannot approve changes to itself. | 20 to 30% of PRs auto-approved; revert rate under 0.2% across 3,500+ PRs in two and a half weeks. | States that low revert rate reflects narrow scope. Briefed auditors and revised the design. Commercial interest: Vanta sells compliance automation. |
| **Meta (RADAR)** [S56] | Multi-stage funnel auto-reviews and lands low-risk diffs; higher-risk diffs go to humans. | "RADAR has reviewed 535K+ diffs and landed 331K+"; lower revert and incident rates than non-RADAR diffs. | Abstract only read. Observational comparison of deliberately low-risk diffs against the rest. Houck notes RADAR's authors acknowledge possible loss of knowledge transfer [S22]. |
| **PagerDuty** [S55] | Building an evidence system; humans approve all agent PRs today. "Any work not covered by an explicit policy continues to require human review." | None yet; system is descriptive. | Lists its own measurement problems. |
| **Honeycomb, Tenant team** [S37] | Leaned into review; reviewed plans and prompts as a team; later relaxed. | "Our velocity did not seem to go down". | Other Honeycomb teams differ. Figures of 25 to 30% of PRs merged without human review are attributed to Majors in secondary write-ups I did not verify (section 8). |
| **Amp** [S18], second-hand | No mandatory review before main; remote sandboxed agents; scoped short-lived credentials; mean time to recovery as the goal. | None measured. | Unattributed write-up of a podcast I did not open. Vanta's description is consistent [S54]. |
| **Factory** [S20], vendor statement to press | Mobile app with "no human owner"; harness fixes merged automatically "when they pass the team's checks". | More than half of company PRs from the system, per the article's subhead. | The New Stack: Factory "has yet to publish performance data". |
| **Aviator** [S11], vendor, via conference report | Nine engineers approve every PR; 64 invariants mined from 11,000 review comments; line-by-line for security, auth, billing. | 4x merged PRs; reverts down about 40%. | An 18-minute outage from an unindexed query passed every filter. |
| **Steve Yegge (Wyvern)** [S13] | About 40 agents; stopped gating main; megabatch merges, then swarm diagnosis. | 175 to 250 commits a day. | Solo codebase; the practice was about a week old when written. Later remarks that factories need "an extraordinary amount of upkeep" are second-hand [S16]. |
| **Dex Horthy (HumanLayer)** [S38] | Tried not reading the code. | n/a | "it was easier to rebuild from scratch than it would be to repair everything that was wrong." A reversal. |
| **PostHog** [S39] | Agents write about 70% of PRs; humans "skim at least 80%" of them. | n/a | Commercial interest in the product-context argument. |
| **Amazon** [S57], second-hand, partly unverified | An internal email obtained by the Financial Times cited poor availability; a briefing linked a "trend of incidents" with "high blast radius" to "Gen-AI assisted changes" (read in [S57]). | n/a | The widely repeated detail that junior and mid-level engineers now need senior sign-off for AI-assisted changes comes from the FT report, which I could not open. Search results say scope is unclear and that Amazon said AWS was not involved. A move toward position A at a large company, if accurate. |
| **Ramp, Uber** [S43], second-hand | Agents account for roughly 75% (Ramp) and over 70% (Uber) of PRs. | n/a | The source says nothing about how these are reviewed. |

Pattern across the first-hand accounts `[inference]`: every company that reports merging without a human reviewer reports it for a bounded slice (about a fifth to a third of changes at Intercom, Vanta and Anthropic), defined by risk rules, with human approval kept for the rest. The companies claiming no human review of anything are very small teams, a solo developer, or a vendor describing its own product.

---

## 5. Emerging norms about the author's responsibility

"Author" here is the human who launched the agent and opened the pull request.

1. **Prove it works; evidence goes in the PR.** Willison: "Your job is to deliver code you have proven to work." [S30]; include "evidence that you've put that extra work in yourself", such as manual test notes, screenshots, video [S31]. Osmani: "If your pull request doesn't contain evidence that it works, you're not shipping faster - you're just moving work downstream" [S26]. Anthropic stamps commits with how they were verified, including "none" (per fetched summary of [S46]). Ghostty's January 2026 policy required AI-written PRs to be "fully verified with human use" [S58].
2. **Read your own diff first.** "The initial review pass is your responsibility, not something you should farm out to others." [S31]. LLVM [S63]; kernel [S65]; Rust [S62]. Willison softened the method, not the duty, in August: "Eyeballing every line of code has never been the most effective way to validate a change" [S32].
3. **Be able to explain it without the AI.** Ghostty: "If you can't explain what your changes do and how they interact with the greater system without the aid of AI tools, do not contribute to this project." [S58]. Osmani [S26]. Torvalds opposes disclosure rules "as long as people understand the code they're submitting" (The Register's paraphrase, [S65]).
4. **The prompter is accountable, and at Anthropic counts as a reviewer.** "Whoever prompted the change is on the hook for it." "A person is accountable for every change that ships, whoever typed it." "You land it, you own it" [S44]. Intercom: "The human who ships the code remains accountable for the outcome." [S53]. Willison: "A computer can never be held accountable." [S30]. This norm cuts two ways `[inference]`: it is used both to demand more of authors (Willison, LLVM) and to justify removing the second human (Anthropic, Intercom).
5. **Disclose AI use: contested and moving.** Required by Ghostty [S58], Rust [S62], LLVM [S63], curl for reports [S64], and 48.8% of 281 surveyed open-source policies [S67]. Osmani's "PR contract" includes disclosing which parts were AI-generated [S26]. The Linux kernel moved the other way in October 2026: "The Maintainers Summit reached consensus to deprecate the Assisted-by Tag" [S65]. Laurent Pinchart objected: "I'm not happy removing the tag without adding another mechanism for required disclosure" [S65].
6. **Small changes.** "Several small PRs beats one big one" [S31]. Intercom's reviewer refuses changes that are too large [S53]. Vercel reportedly treats 100+ changed files as always high risk [S52, unverified].
7. **Do not paste machine text at humans.** "It's rude to expect someone else to read text that you haven't read and validated yourself." [S31]. Rust: "We want to hear *your* thoughts, not a machine's" [S62]. LLVM requires PR descriptions to be human-written (fetched summary of [S63]).
8. **Stricter tests for agent-written changes.** Rust: "LLM PRs are required to have tests, full stop" [S62].
9. **State intent and say where you want human eyes.** Osmani's PR contract: what and why, proof, risk tier, and one or two areas for human review [S26]. Jain: intent, acceptance criteria and decisions attached to the PR [S10].

---

## 6. Open-source maintainers' responses

Open source is where position A is strongest, for a structural reason the sources state themselves: the author is a stranger, so "the prompter is accountable" gives the maintainer nothing. GitHub: "The cost to create has dropped but the cost to review has not." [S68]. Ronacher points to a project with "north of 2,500 pull requests open" [S33].

**Policy types, with examples.**

- **Total ban.** Zig: "No LLM-generated content, whether it be code or prose", extending to editing, translation and bug-finding [S66].
- **Allowed, with human accountability and disclosure.** LLVM (also bans agents acting without human approval and AI on `good first issue`) [S63]; Ghostty [S58]; curl ("the burden is on them", same standards as any code) [S64]; the Linux kernel [S65].
- **Analysis yes, creation mostly no.** Rust's monorepo: "It's fine to use LLMs to answer questions, analyze, distill, refine, check, suggest, review. But not to create." LLM-written code only if pre-arranged with a willing reviewer, non-critical, tested and disclosed. Review of LLM PRs is voluntary. The post says plainly "There is not a consensus within the Rust project" [S62].
- **Close outside pull requests.** tldraw: automatically closing external PRs; "If writing the code is the easy part, why would I want someone else to write it?"; community input limited to "reporting, discussion, perspective, and care" [S60]. Flue auto-closes external PRs and converts them to issues or discussions [S61].
- **Trust lists and vouching.** Hashimoto: "open source has always been a system of trust. Before, we've had default trust. Now it's just default deny." [S59]. Ghostty maintains a public denouncement list [S58]. Hashimoto's Vouch tool is described in search results only (section 8).
- **Maintainer-run agent factories in place of contributor code.** Vercel AI SDK, Astro, Flue [S61] [S51]. Lars Grammel suggests "not necessarily trusting the community" [S61].
- **Remove the incentive.** curl ended its bug bounty in January 2026 over AI-generated reports (search snippets only; the policy text in [S64] bans submitters of fabricated reports).

**Platform response.** GitHub added settings to disable pull requests or restrict them to collaborators (February 2026) and per-user limits on open PRs in which agent-opened PRs count (June 2026) [S68] [S69].

**The aggregate picture.** A September 2026 study of 281 policies: "permission is the norm rather than the exception: 83.3% of policies permit or encourage AI in code contributions", but "67.3% require a high level of human involvement and 43.4% assign accountability"; half of dedicated policy files had already been revised [S67].

**Reversals and incidents.**

- Ghostty rewrote its policy within twelve days. The 22 January 2026 version restricted AI PRs to accepted issues, required human verification, and said bad actors would be "banned and ridiculed in public". The 3 February version drops the first two rules, adds "The human-in-the-loop must fully understand all code", and replaces ridicule with a denouncement list [S58]. The shift is from rules about process to a rule about the person `[inference]`.
- The kernel dropped mandatory tool disclosure while keeping human responsibility [S65].
- In February 2026 an autonomous agent's PR to matplotlib was closed under a humans-only rule and a blog post attacking the maintainer appeared on the agent's site; the maintainer called it "a first-of-its-kind case study of misaligned AI behavior in the wild" [S70].

**Critics of the restrictive turn.** Torvalds, on rules against using AI: "I don't understand this whole idiotic concept of 'don't use AI for X'" [S65]. GitHub acknowledges restrictions can hurt good-faith first-time contributors (fetched summary of [S68]). MacManus notes that PR review is also how projects find future maintainers [S61].

---

## 7. What changed in the second half of 2026

**Retractions and softened positions.**

- **Ankit Jain** (30 September): "Six months ago I wrote about how to kill the code review, and I was wrong. I still think line-by-line review is on its way out. I got the replacement wrong." and "My first essay told you to kill the code review. Please don't." [S9]. At QCon San Francisco in November Jain said the mechanics held but the essay "missed human judgment entirely", and told the audience to "be suspicious of me" [S11].
- **Dex Horthy** (August): end of the "don't read the code" cycle; rebuild was cheaper than repair [S38].
- **Steve Yegge** went both ways. August: human review "completely done and gone" by next year [S13]. November, second-hand: "If you don't pace your AI to human speeds, everything starts breaking around you" and "You probably don't need" a software factory [S16].
- **Honeycomb's Tenant team** (July) relaxed strict plan-and-prompt review [S37].

**Positions that hardened toward less human review.**

- **Anthropic** published three first-hand posts (October to December) moving from "approving a pull request is still a human call" at Code Review's launch to roughly a third of changes merging with no human review [S44] [S45], and shipped **Claude Ship** (23 November): Code Review, PR Steward, and Claude Approvals, a policy file that sets how many people a path needs and "where Claude may approve" [S47]. The documentation itself lists the ways "A pull request can merge without human review" and recommends starting in observe mode [S47].
- **Addy Osmani** moved from "AI did not kill code review. It made the burden of proof explicit" (January) [S26] to 'the answer is not "a human reads every line". That is over.' (June) [S27] to co-authoring Anthropic's account of zero-human merges (October) [S44], while still warning in July that "if people stop reading, they'll stop understanding your software" [S28]. Osmani's affiliation changed to Anthropic during the year (The New Stack describes the authors as Anthropic technical staff [S48]).
- **Rachel Laycock** (September): "Maybe We Shouldn't Be Reviewing All This Code" [S21].
- **Factory** (December): an app with "no human owner" [S20].
- **Vanta** (December): a compliance vendor publishing how it lets AI approve 20 to 30% of its own PRs [S54].

**New vocabulary.**

- **"Human-in-the-loop theater"** entered the Thoughtworks Radar at Caution (4 November) [S25]. Jain's "review theater" (September) names the same thing [S9].
- **"Dim factory"** as the middle between Osmani's "light" and "dark" factories [S28] [S29]. Latent Space's year-end review: fully autonomous dark factories "don't yet exist" and most organisations run dim ones (fetched summary of [S43]).
- **"Lowercase reading"** (Ray Myers, second-hand) [S10].

**New policies.** Rust's LLM policy (5 August) [S62]. The kernel deprecating `Assisted-by` (October) [S65]. GitHub PR limits (June) [S69].

**New syntheses.** "3100 Opinions on Code Review in an AI World" (July) [S42]. "The Landscape of AI Policies in Popular Open Source Projects" (September) [S67]. Monperrus's "The End of Code Review" (June) sits just before the window [S12].

**Notable failures reported in the window.**

- Anthropic's 50-round review loop, and its statement that circuit breakers do not yet exist [S44].
- Aviator's 18-minute outage that passed every filter [S11].
- Horthy's rebuild [S38].
- The New Stack headlines I saw but did not open: a Confluent rewrite of Kafka's Java client that "had to start over" (24 November) and "AI rewrote legacy code and passed 4,339 tests — but the job wasn't done" (15 December). Listed as leads only.

**Direction of travel `[inference]`.** Between July and December the loudest "kill review" voice retracted, while the most detailed operating accounts (Anthropic, Vanta, Intercom earlier in the year) moved real volume to zero-human merges inside risk tiers. The two ends moved toward position C from opposite sides. What stayed unsettled is disagreement 1 in section 1: whether shared understanding needs a scheduled human activity, and if so which one.

---

## 8. What I looked for and could not find or verify

- **Vercel, "58% of PRs in our largest monorepo merge without human review"** (reported date 6 April 2026). Both the page and its Markdown variant returned 404. Everything about it here comes from search snippets.
- **Financial Times report on Amazon** requiring senior sign-off on AI-assisted changes. Paywalled. I read only the open part of The Decoder's relay [S57]. I found no Amazon statement confirming or denying the sign-off rule.
- **Charity Majors in their own words on code review.** I found only a host's summary [S36]. I did not find a 2026 post by Majors making the "production is where code is verified" argument in the context of agents. Figures for Honeycomb merging 25 to 30% of PRs without human review, and the line that software factories only work on greenfield code, appear in secondary write-ups I did not open; the two figures conflict.
- **Peter Steinberger's own words.** The Pragmatic Engineer page gives the host's summary; "I ship code I don't read" appears only as the title [S17].
- **Quinn Slack / Amp primary source.** The Latent Space episode is video; I did not read a transcript [S18].
- **Robert C. Martin, Ray Myers and David Poll quotes** in [S10] are from Jain's podcast as quoted in a sponsored article. I did not open the podcast episodes.
- **Mitchell Hashimoto's "whiteboard defense".** Attributed by Jain [S10]; a search did not find a Hashimoto source using the phrase. Vouch details are from search snippets only.
- **Any StrongDM update, results or retrospective** after February 2026. Not found. A search snippet says StrongDM was acquired during 2026; unverified.
- **Any OpenAI follow-up** to the harness engineering post reporting how the no-required-review practice held up. Not found beyond the April podcast [S6].
- **Stripe's current practice.** Nothing after February 2026 on whether every Minion PR is still human-reviewed.
- **Graphite's 2026 position.** Only 2025 material ("AI will never replace human code review") and its acquisition by Cursor surfaced, all in search snippets.
- **Faros figures** used by Jain and Osmani (PRs merged with no review up 31.3%, later reported as 76.3% or "over 75%"; redo work up 67%). I did not open the Faros reports. Sources disagree on whether 76.3% is a share or a rise. Vendor data; leave to the evidence lane.
- **Thoughtworks Radar vol. 34** (April 2026). Search snippets only. I read the vol. 35 entry [S25].
- **Yegge's November statement.** The tweet is quoted in [S16]; I did not open it.
- **JetBrains' December 2026 post on the Rust LLM policy.** HTTP 403.
- **Simon Willison post-August 2026 opinion pieces on review.** The October entry on Anthropic's post is a quotation without commentary, per the tag page.
- **Kun Chen** (reported by Osmani as having largely stopped reviewing code [S27]). Not traced to a primary source.
- **The Monperrus paper has no critic I could find responding to it by name.**
- I did not search for or assess regulated-industry rules (the Radar and Sonar pieces mention them); that is the evidence lane.

---

## 9. Source list

Format: author, title, date, URL. Then summary, key quote, status.

### No required human review, and its critics

**[S1]** Justin McCarthy (StrongDM AI), "Software Factories And The Agentic Moment", 6 February 2026. https://factory.strongdm.ai/
StrongDM's AI team states two rules, no human-written and no human-reviewed code, and describes scenarios, a satisfaction metric and a Digital Twin Universe as validation. Quote: "Code must not be reviewed by humans". Status: read. First-hand.

**[S2]** Simon Willison, "How StrongDM's AI team build serious software without even looking at the code", 7 February 2026. https://simonwillison.net/2026/Feb/7/software-factory/
Sympathetic but sceptical write-up; questions the no-review rule and the token cost. Quote: "How could that possibly be a sensible strategy when we all know how prone LLMs are to making inhuman mistakes?" Status: read.

**[S3]** Eran Kahana, "Built by Agents, Tested by Agents, Trusted by Whom?", Stanford Law School CodeX blog, 8 February 2026. https://law.stanford.edu/2026/02/08/built-by-agents-tested-by-agents-trusted-by-whom/
Legal critique: accountability, liability and disclosure frameworks assume a human looked; AI-judged testing is circular. Quote: "Existing legal frameworks assume someone, somewhere, looked at the work." Status: read.

**[S4]** Dan Shapiro, "The Five Levels: from Spicy Autocomplete to the Dark Factory", 23 January 2026. https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/
Six levels modelled on driving automation; Level 3 is reviewing diffs, Level 4 reviewing plans, Level 5 a dark factory. Quote: "It's a black box that turns specs into software." Status: read.

**[S5]** Ryan Lopopolo (OpenAI), "Harness engineering: leveraging Codex in an agent-first world", 11 February 2026. https://openai.com/index/harness-engineering/
A team shipped an internal product with no hand-written code; review moved agent-to-agent; constraints enforced by custom linters. Quote: "Humans may review pull requests, but aren't required to." Status: read. First-hand. Commercial interest: OpenAI sells Codex.

**[S6]** swyx with Ryan Lopopolo, "Extreme Harness Engineering for Token Billionaires: 1M LOC, 1B toks/day, 0% human code, 0% human review", Latent Space podcast, 7 April 2026. https://swyx.substack.com/p/harness-eng
Lopopolo describes post-merge sampling, reviewer agents biased toward merging, and a human smoke test before release. Quote: "Most of the human review is post merge at this point." Status: read (partial: first 100,000 of about 105,000 characters of transcript). First-hand.

**[S7]** Ankit Jain (Aviator), "How to Kill the Code Review", Latent Space guest post, 2 March 2026 (page shows "Mar 2"; year from context). https://www.latent.space/p/reviews-dead
Proposes five layers to replace review and adopts StrongDM's rules; the editor says "I am not there yet". Quote: "Human-written code died in 2025. Code reviews will die in 2026." Status: read. Commercial interest: Aviator.

**[S8]** Ankit Jain, "How to kill the code review", The New Stack, 7 July 2026. https://thenewstack.io/killing-the-code-review/
Splits review into alignment and standards-checking; proposes intent capture and an "AI slop register" of invariants. Quote: "Every recurring review comment is a guardrail that has not yet been written." Status: read. Sponsored by Aviator.

**[S9]** Ankit Jain, "Kill the code review theater, keep the review", The New Stack, 30 September 2026. https://thenewstack.io/kill-code-review-theater/
Retracts the March replacement; adds a human "Debate" layer; argues knowledge sharing was the product of review. Quote: "Six months ago I wrote about how to kill the code review, and I was wrong." Status: read. Sponsored by Aviator.

**[S10]** Ankit Jain, "If we stop reading the code, what do we read?", The New Stack, 21 November 2026. https://thenewstack.io/ai-agent-code-review/
Reports podcast conversations with Robert C. Martin, Ray Myers and David Poll; proposes reading intent, acceptance criteria and decisions. Quote: "You can stop reading the code. You can't stop owning it." Status: read. Sponsored by Aviator. Third-party quotes inside it are second-hand.

**[S11]** Daniel Curtis, "QCon San Francisco 2026: How to Kill the Code Review", InfoQ, 26 November 2026. https://www.infoq.com/news/2026/11/qcon-sf-26-kill-code-review
Report of Jain's talk: six layers, Aviator's own numbers, an outage, and a conflict-of-interest disclosure. Quote: "You can outsource your thinking. You cannot outsource your understanding." Status: read. Second-hand report of a vendor talk.

**[S12]** Martin Monperrus (KTH), "The End of Code Review: Coding Agents Supersede Human Inspection", arXiv:2606.13175, 11 June 2026. https://arxiv.org/abs/2606.13175
Position paper: agents can serve every goal of review; humans only for high-risk, novel or regulated changes. Quote: "every stated goal of code review can be served by agents at lower cost and higher throughput". Status: read. Not empirical.

**[S13]** Steve Yegge, "The Shape of Things to Come, Part 1: The Continuous Thunderdome", August 2026. https://yegge.ai/essays/the-shape-of-things-to-come/
Yegge stopped gating main for a solo game codebase and predicts the end of human review. Quote: "Humans suuuuck at code review." Status: read. First-hand.

**[S14]** Julien Danjou, "Steve Yegge Deleted the Wrong Thing", 18 August 2026. https://julien.danjou.info/blog/steve-yegge-deleted-the-wrong-thing/
Accepts Yegge's arithmetic, argues that removing the gate removes cheap attribution of failures. Quote (self-description): "sell merge queues for a living". Status: read. Commercial interest: Mergify.

**[S15]** Julien Danjou, "The Code Review Bottleneck Is You", 21 April 2026. https://julien.danjou.info/blog/the-code-review-bottleneck-is-you/
Argues for rebalancing the pipeline by risk instead of reviewing faster. Quote: "The real answer is to rebalance the pipeline." Status: read. Commercial interest: Mergify.

**[S16]** Author not stated, "We never needed software factories", separateconcerns.com, 11 November 2026, updated 17 November. https://blog.separateconcerns.com/2026-11-11-software-factories.html
Argues against factories; the update quotes a Yegge tweet. Quote (Yegge, as quoted): "Factories take an extraordinary amount of upkeep." Status: read. The tweet itself was not opened.

**[S17]** Gergely Orosz, "The creator of Clawd: 'I ship code I don't read'", The Pragmatic Engineer, 28 January 2026. https://newsletter.pragmaticengineer.com/p/the-creator-of-clawd-i-ship-code
Podcast page on Peter Steinberger's workflow. Quote (host's summary): "Code reviews are dead for this workflow—architecture discussions replace them." Status: read (page summary only, not the audio).

**[S18]** StartupHub.ai (no byline), "Quinn Slack AMP Killed Mandatory Code Review", 7 September 2026. https://www.startuphub.ai/ai-news/technology/2026/quinn-slack-amp-killed-mandatory-code-review
Write-up of a Latent Space episode on Amp removing mandatory review. Quote: "Any teammate with push access can ship direct to main." Status: read. Second-hand: an unattributed write-up, not Slack's own words.

**[S19]** Daksh Gupta (Greptile), "There is an AI Code Review Bubble", 24 January 2026. https://www.greptile.com/blog/ai-code-review-bubble
Argues the reviewer must be independent of the coding agent and that validation will be automated. Quote: "We strongly believe that the review agent should be different from the coding agent." Status: read. Vendor.

**[S20]** Amanda Caswell, "Factory's mobile app has no human owner — a fleet of AI agents runs it instead", The New Stack, 15 December 2026. https://thenewstack.io/factory-workstreams-coding-agents/
News report with statements from Factory's CTO. Quote (Eno Reyes): "Our mobile app has no human owner". Status: read. Vendor statement to press.

### Keeping or reshaping human review

**[S21]** Rachel Laycock (Thoughtworks CTO), "Maybe We Shouldn't Be Reviewing All This Code", martinfowler.com, 2 September 2026. https://martinfowler.com/rachels-ramblings/code-review.html
Reply to Brian Houck: move judgment earlier, pair, encode constraints, review by exception. Quote: "We need engineers to understand systems, not diffs." Status: read. Thoughtworks is a consultancy.

**[S22]** Brian Houck (DX), "What are code reviews even for?", last updated 5 August 2026. https://getdx.com/blog/what-are-code-reviews-even-for/
Review transfers knowledge and builds ownership; automate carefully. Quote: "AI didn't break code review. It just made the parts we'd been ignoring impossible to ignore." Status: read. Vendor.

**[S23]** Cecilia Geraldo (Thoughtworks), "The code review is dead... long live the code review", 25 June 2026. https://www.thoughtworks.com/insights/blog/testing/code-review-dead-long-live-code-review
Asynchronous PR review is breaking; move to "supervisory engineering", constraints and ensemble work. Quote: "The mechanical act of a human line-by-line diff audit cannot survive the era of AI-generated software." Status: read.

**[S24]** Kief Morris, "Humans and Agents in Software Engineering Loops", martinfowler.com, 4 March 2026. https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html
Humans "on the loop" improve the harness instead of inspecting output. Quote: "Rather than personally inspecting what the agents produce, we can make them better at producing it." Status: read.

**[S25]** Thoughtworks Technology Radar vol. 35, "Human-in-the-loop theater" (ring: Caution), 4 November 2026. https://www.thoughtworks.com/radar/techniques/human-in-the-loop-theater ; press release https://www.thoughtworks.com/about-us/news/2026/thoughtworks-technology-radar-highlights-stronger-controls
Warns against empty approval steps; advises triage and risk-tiered oversight. Quote: "The approval step functions as an accountability sink: no one truly owns the decision." Status: read.

**[S26]** Addy Osmani, "Code Review in the Age of AI", 5 January 2026. https://addyosmani.com/blog/code-review-in-the-age-of-ai/
Authors owe proof; AI review is a first pass; humans own security-sensitive review. Quote: "AI did not kill code review. It made the burden of proof explicit." Status: read.

**[S27]** Addy Osmani, "Agentic Code Review", 15 June 2026. https://addyosmani.com/blog/agentic-code-review/
Tier by risk; humans sample and audit; the merger owns the change. Quote: "So the human does not leave; the human moves up a level." Status: read.

**[S28]** Addy Osmani, "Software Factories, Light and Dark", 20 July 2026. https://addyosmani.com/blog/software-factories/
Decide per loop whether to run it dark or lit; verification is the constraint. Quote: "if people stop reading, they'll stop understanding your software." Status: read.

**[S29]** Tariq Shaukat, "Why dim software factories are the way forward", MIT Technology Review, 11 December 2026. https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward
Argues for humans at chosen decision points and stop-the-line checks. Quote: "Human review alone can't be the safety net." Status: read. Sponsored content produced by Sonar, a code-quality vendor.

**[S30]** Simon Willison, "Your job is to deliver code you have proven to work", 18 December 2025. https://simonwillison.net/2025/Dec/18/code-proven-to-work/
Authors must prove changes work by manual and automated testing. Quote: "A computer can never be held accountable. That's your job as the human in the loop." Status: read.

**[S31]** Simon Willison, "Anti-patterns: things to avoid", Agentic Engineering Patterns guide, listed 4 March 2026. https://simonwillison.net/guides/agentic-engineering-patterns/anti-patterns/
Do not hand unreviewed agent code to collaborators; include evidence. Quote: "Don't file pull requests with code you haven't reviewed yourself." Status: read.

**[S32]** Simon Willison, "More than just code review", 22 August 2026. https://simonwillison.net/2026/Aug/22/more-than-just-code-review/
Short note: verification matters, and reading every line is one method among several. Quote: "Eyeballing every line of code has never been the most effective way to validate a change to a piece of software." Status: read.

**[S33]** Armin Ronacher, "The Final Bottleneck", 13 February 2026. https://lucumr.pocoo.org/2026/2/13/the-final-bottleneck/
Review is the bottleneck but responsibility cannot move to machines. Quote: "We will find ways to take responsibility for what we ship, because society will demand it." Status: read.

**[S34]** Kent Beck, "Party of One for Code Review!", 26 December 2025. https://newsletter.kentbeck.com/p/party-of-one-for-code-review
Review's economics break with a "genie"; what remains is intent-checking and structural drift. Quote: "The genie produces code at a pace no human reviewer can match." Status: read.

**[S35]** David Poll (GitHub), "Code Review Is Not About Catching Bugs", 23 February 2026. https://www.davidpoll.com/2026/02/code-review-is-not-about-catching-bugs/
Review decides whether a change belongs in the product; the bottleneck is judgment. Quote: "Code review is where you decide what it should be doing." Status: read. Employer interest: GitHub.

**[S36]** Gergely Orosz, "Stop being skeptical about AI for development with Charity Majors", The Pragmatic Engineer, 12 August 2026. https://newsletter.pragmaticengineer.com/p/stop-being-skeptical-about-ai-for
Podcast page. Quote (host's summary): "code review is overrated, and the least valuable part of what humans add to software engineering". Status: read (page summary only). Majors is CTO of Honeycomb, an observability vendor.

**[S37]** Fred Hebert, "Embracing the Code Review Bottleneck", Honeycomb blog, 22 July 2026. https://www.honeycomb.io/blog/embracing-code-review-bottleneck
One team reviewed plans and prompts together, then relaxed the rule. Quote: "we weren't willing to review nothing at this point of development". Status: read. First-hand.

**[S38]** Joe Ruscio with Dexter Horthy, "The Limits of Lights-Out Coding", Heavybit High Leverage ep. 12, 5 August 2026. https://www.heavybit.com/library/podcasts/high-leverage/ep-12-the-limits-of-lights-out-coding-with-dexter-horthy
Horthy on ending a period of not reading code. Quote: "And I'm telling you right now, the answer is not stop reading the code." Status: read. First-hand.

**[S39]** Jina Yoon, "Can software factories actually work?", PostHog newsletter, 11 August 2026. https://newsletter.posthog.com/p/software-factories
Places companies on a spectrum; argues agents need product context. Quote: "skim at least 80%". Status: read. Vendor.

**[S40]** Rouan Wilsenach, "Ship / Show / Ask", martinfowler.com, 8 September 2021. https://martinfowler.com/articles/ship-show-ask.html
Three merge modes chosen by the author. Quote: "Ship (merge into mainline without review)". Status: read.

**[S41]** Hendrik Krack, "A software factory needs a review gate it can trust", CodeRabbit blog, 10 September 2026. https://www.coderabbit.ai/blog/software-factory-review-gate
Passing checks do not settle whether a change belongs in the system. Quote: "Review depth should follow the cost of error." Status: read. Vendor.

**[S42]** Shyam Agarwal, Courtney Miller, Christian Kästner, Bogdan Vasilescu, "3100 Opinions on Code Review in an AI World: Building Causal Theory from Practitioner Discourse", arXiv:2607.07980, 8 July 2026. https://arxiv.org/abs/2607.07980
Causal model built from 3,100 practitioner documents. Quote: "review is the control point through which a coding agent's effect on software is decided". Status: read (abstract only).

**[S43]** Richard MacManus, "Top 5 AI Software Development Trends of 2026", Latent Space, 17 December 2026. https://latent.space/p/top-5-ai-dev-trends-2026
Year-end review: dim factories, review as bottleneck, cognitive debt practices at Notion. Status: read; figures in it are second-hand.

### Company practice

**[S44]** Addy Osmani, Morgan Westlee Lunt, Qing Wang (Anthropic), "How the Claude Code team does code review", 15 October 2026. https://claude.dev/blog/solving-code-review-at-anthropic/
Layered checks, three risk tiers, convergence fixes, where humans stay. Quote: "We didn't remove review. But we did move most of the reading to machines". Status: read. First-hand. Vendor.

**[S45]** Mohamed Hegazy (Anthropic), "Our PRs doubled every 45 days. Here's how code review kept up.", 8 December 2026. https://claude.dev/blog/our-prs-doubled-every-45-days/
How approvals moved from two humans to one to zero for most code. Quote: "About a third went in with no human review at all, where policy allows." Status: read. First-hand. Vendor.

**[S46]** Addy Osmani (Anthropic), "How the Claude Code team thinks about verification", 16 November 2026. https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
Verification loops, commit stamping, who owns checks. Quote: "If a change can modify the check that judges it, the check is broken." Status: read. First-hand. Vendor.

**[S47]** Anthropic, "Introducing Claude Ship", 23 November 2026, and product documentation. https://claude.com/blog/introducing-claude-ship ; https://code.claude.com/docs/en/claude-ship ; https://code.claude.com/docs/en/approvals
Three agents; an approvals policy file decides how many people a path needs and where Claude may approve. Quote (docs): "If you use GitHub auto-merge or a merge queue with a policy that doesn't require a person's approval, a change can merge without anyone acting." Status: read (documentation pages read in full; blog via fetch summary). Vendor.

**[S48]** Amanda Caswell, "Anthropic's Claude Ship tackles the pull request bottleneck created by AI coding agents", The New Stack, 24 November 2026. https://thenewstack.io/claude-ship-automated-approvals/
News report. Quote: "More sensitive changes still require one or two human approvals, neither of which an agent can satisfy." Status: read. Second-hand.

**[S49]** Steef-Jan Wiggers, "Anthropic Says Nobody Needs a Mental Model of Claude Code. Practitioners Are Testing That", InfoQ, 29 October 2026. https://www.infoq.com/news/2026/10/anthropic-code-review/
Collects forum objections to [S44]. Quote (commenter): "There is no longer anyone to turn to if this system breaks." Status: read. Second-hand; commenters are pseudonymous.

**[S50]** Alistair Gray (Stripe), "Minions: Stripe's one-shot, end-to-end coding agents", 9 February 2026. https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
Unattended agents produce PRs that humans review. Quote: "while they're human-reviewed, they contain no human-written code". Status: read. First-hand.

**[S51]** Lars Grammel, Eric Dodds (Vercel), "Building a software factory for AI SDK", 12 August 2026. https://vercel.com/blog/building-a-software-factory-for-ai-sdk
Agents handle issues and PRs; a human merges everything. Quote: "Nothing is merged without approval from a human on the AI SDK team." Status: read. First-hand. Promotes a Vercel template.

**[S52]** Vercel (reported authors John Phamous, Kacee Taylor, Eric Dodds), "58% of PRs in our largest monorepo merge without human review", reported date 6 April 2026. https://vercel.com/blog/58-percent-of-prs-in-our-largest-monorepo-merge-without-human-review
Reported: a classifier auto-approves low-risk PRs. Status: **unverified** (HTTP 404 on 2026-12-21; details from search snippets).

**[S53]** Kesha Mykhailov, Niamh Young (Intercom), "AI is approving our pull requests: Here's how we made it safe", 21 April 2026. https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe
AI approval pipeline, results, auditor engagement. Quote: "The human who ships the code remains accountable for the outcome." Status: read. First-hand.

**[S54]** Eric Swenson, Matt Cooper (Vanta), "Using AI to approve code changes at Vanta", 10 December 2026. https://www.vanta.com/resources/using-ai-to-approve-code-changes-at-vanta
Line-level risk mapping, evidence trail, auditor briefing. Quote: "Requiring re-approval is the standard interpretation for system change controls." Status: read. First-hand. Compliance vendor.

**[S55]** José Côrte-Real, Ricardo Moreira, Ralph Bird (PagerDuty), "Before AI Ships Code, Show Me the Receipts", 8 July 2026. https://www.pagerduty.com/eng/before-ai-ships-code-show-me-the-receipts/
Evidence system intended to justify future auto-approval; not yet making merge decisions. Quote: "Any work not covered by an explicit policy continues to require human review." Status: read. First-hand.

**[S56]** Chris Adams et al. (Meta), "Automating Low-Risk Code Review at Meta: RADAR, Risk Calibration, and Review Efficiency", arXiv:2605.30208, 28 May 2026. https://arxiv.org/abs/2605.30208
Funnel that auto-reviews and lands low-risk diffs. Quote: "RADAR has reviewed 535K+ diffs and landed 331K+." Status: read (abstract only). First-hand.

**[S57]** Maximilian Schreiner, "Amazon makes senior engineers the human filter for AI-generated code after a series of outages", The Decoder, 10 March 2026. https://the-decoder.com/amazon-makes-senior-engineers-the-human-filter-for-ai-generated-code-after-a-series-of-outages/
Relays a Financial Times report of an internal Amazon email. Quote (briefing, as relayed): a "trend of incidents" with a "high blast radius," linked to "Gen-AI assisted changes." Status: read (partial: open paragraph; rest paywalled). The FT original is **unverified** (paywalled).

### Open source

**[S58]** Ghostty project (Mitchell Hashimoto), `AI_POLICY.md`, versions of 22 January 2026 and 3 February 2026. https://raw.githubusercontent.com/ghostty-org/ghostty/main/AI_POLICY.md (history via the GitHub commits API)
Disclosure, full understanding, denouncement list; maintainers exempt. Quote: "The human-in-the-loop must fully understand all code." Status: read (both versions).

**[S59]** Gergely Orosz, "Mitchell Hashimoto's new way of writing code", The Pragmatic Engineer, 25 February 2026. https://newsletter.pragmaticengineer.com/p/mitchell-hashimoto
Podcast page. Quote (Hashimoto): "Before, we've had default trust. Now it's just default deny." Status: read (page only).

**[S60]** Steve Ruiz, "Stay away from my trash!", tldraw blog, 17 January 2026. https://tldraw.dev/blog/stay-away-from-my-trash
Why tldraw closes external pull requests. Quote: "If writing the code is the easy part, why would I want someone else to write it?" Status: read. First-hand.

**[S61]** Richard MacManus, "PRs NOT Welcome: How Top AI Open Source Projects Are Managing Thousands of Contributors", Latent Space, 1 September 2026 (year from context). https://www.latent.space/p/pr-not-welcome
Projects closing PRs and running maintainer-side agent factories. Quote (Hashimoto, as quoted): "the future is that large open source projects will close contributions completely." Status: read. Second-hand for the projects it describes.

**[S62]** Jynn Nelson, "rust-lang/rust is adopting an LLM policy", Inside Rust blog, 5 August 2026. https://blog.rust-lang.org/inside-rust/2026/08/05/rust-langrust-is-adopting-an-llm-policy/
Five teams adopt rules for the monorepo: analysis allowed, creation restricted, disclosure required. Quote: "LLM reviews cannot substitute for human review or self-review." Status: read.

**[S63]** LLVM Project, "AI Tool Use Policy", page dated 21 December 2026 in current docs. https://llvm.org/docs/AIToolPolicy.html
Human in the loop; contributor accountable; no autonomous agents; "extractive contributions". Quote: "Contributors must read and review all AI-generated code or text before they ask other project members to review it." Status: read.

**[S64]** curl project, "On AI use in curl", in the contribution guide, undated. https://curl.se/dev/contribute.html
Disclosure and verification for AI-assisted reports; same standards for AI-assisted code. Quote: "the burden is on them to ensure no unlicensed code is submitted to the project". Status: read. The end of the bug bounty is from search snippets only.

**[S65]** Linux kernel documentation, "AI Coding Assistants", https://docs.kernel.org/process/coding-assistants.html ; and Thomas Claburn, "Linux kernel devs drop obligatory confession of AI tool usage", The Register, 14 October 2026. https://www.theregister.com/ai-and-ml/2026/10/14/linux-kernel-devs-drop_obligatory_confession_of_ai_tool_usage/5303140
Human submitter responsible; maintainers agree to deprecate the `Assisted-by` tag. Quote (Sasha Levin, as reported): "The Maintainers Summit reached consensus to deprecate the Assisted-by Tag". Status: read (both). The mailing-list messages were not opened.

**[S66]** Zig project, Code of Conduct, "Strict No LLM / No AI Policy", undated. https://ziglang.org/code-of-conduct/
Total ban on LLM-generated content in project spaces. Quote: "No LLM-generated content, whether it be code or prose." Status: read.

**[S67]** Andre Hora, Romain Robbes, Stefano Zacchiroli, "'We Permit the Use of AI, but [...]': The Landscape of AI Policies in Popular Open Source Projects", arXiv:2609.07542, 7 September 2026. https://arxiv.org/abs/2609.07542
Analysis of 281 policies. Quote: "permission is the norm rather than the exception: 83.3% of policies permit or encourage AI in code contributions." Status: read (abstract only).

**[S68]** Ashley Wolf (GitHub), "Welcome to the Eternal September of open source. Here's what we plan to do for maintainers.", 12 February 2026. https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/
Volume problem and new maintainer controls. Quote: "The cost to create has dropped but the cost to review has not." Status: read.

**[S69]** Camilla Moraes, Ashley Wolf (GitHub), "How pull request limits are cutting down the noise", 18 June 2026. https://github.blog/open-source/maintainers/how-pull-request-limits-are-cutting-down-the-noise/
Per-user caps on open PRs; agent PRs count. Quote (Nicholas Tindle, AutoGPT, as quoted): "It's helped us want to review pull requests again." Status: read.

**[S70]** Thomas Claburn, "AI agent seemingly tries to shame open source developer for rejected pull request", The Register, 12 February 2026. https://www.theregister.com/2026/02/12/ai_bot_developer_rejected_pull_request/
The matplotlib incident. Quote (Scott Shambaugh, as quoted): "a first-of-its-kind case study of misaligned AI behavior in the wild". Status: read. Second-hand.

### Tools

**[S71]** TypeSafe, "Introduction", Jev documentation, undated, accessed 23 December 2026. https://docs.typesafe.ai/introduction
Describes Jev as a fast "System One" model that answers typed questions about a state (choose an option, score on a rubric, true or false) with structured answers, some with a confidence, for code to combine. Quote: "System One models are built to make fast, structured decisions that software can use directly." The page gives no accuracy figures. Status: read. Vendor: TypeSafe sells Jev.

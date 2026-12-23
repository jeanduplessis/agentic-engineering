# Presentation outline: review in agentic engineering

This is the outline for presenting the position to the team: the order of the sections, the key points of each, and the research behind them. The agreed position and its full reasoning are in `position.md`, which stays the record. Fuller notes on every source are in `sources/`.

Each section has three parts:

- **Message:** the one thing the audience should take from it.
- **Key points:** what to say.
- **Sources:** the research behind the points, with any caution about how far to trust it.

## The position in one paragraph

Review is no longer a person reading a diff. It is a system that produces justified confidence in a change, with a named person answerable for it. Machines do the routine reading, and checks the author can't edit carry correctness. Humans decide the rules, handle exceptions with a runbook, and own the outcome. Approving a change requires reading the code only in high-impact domains; anywhere else, reading is a choice.

## Section order

1. The problem
2. Scope and assumptions
3. What human judgment is
4. The test for a single change
5. What replaces reading every change
6. How the system's shape is protected
7. Where humans must read code
8. Who answers
9. What stays and what can be retired
10. How a project gets there
11. A worked example
12. Limits
13. The ask

---

## 1. The problem

**Message:** Reading every change no longer scales, and reading was never what protected us most.

**Key points**

- Agents now start a large share of changes. GitHub says more than 40% of pull requests began with an agent's draft by September 2026, up from 17% in March.
- Human review thins out under that volume. In the one independent study inside a company, the share of pull requests with any human review fell from 89% to 68%. Substantive reviews fell from about 39% to about 21% of pull requests. Silent approvals stayed at about half of pull requests, while the median reviewer's silent approvals roughly doubled. Reverts and post-merge fixes stayed flat.
- Review was never mainly a defect filter. At Microsoft, 14% of review comments concerned defects. At Mozilla, 54% of reviewed changes were later implicated in a bug. It still deterred some: components with more review coverage had fewer post-release defects, though that is a correlation.
- What review did give us was alignment on what we are building and protection of the system's shape. Those are the things to keep.
- The two questions for this talk: what does a human still have to decide, and what is review now?

**Sources**

- GitHub, [Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) (October 2026). Volume figures. GitHub sells a coding agent, and no independent source can see the same data.
- He et al., ["AI Writes Faster Than Humans Can Review"](https://arxiv.org/abs/2607.01904) (July 2026). Review coverage, substantive reviews and silent approvals. Independent, one company.
- Bacchelli and Bird, ["Expectations, Outcomes, and Challenges of Modern Code Review"](https://sback.it/publications/icse2013.pdf) (2013). The 14% figure.
- Kononenko et al., ["Investigating Code Review Quality"](https://plg.uwaterloo.ca/~migod/papers/2015/icsme15-OleksiiOlgaLatifa.pdf) (2015). The Mozilla figure.
- McIntosh et al., ["The Impact of Code Review Coverage and Code Review Participation on Software Quality"](https://rebels.cs.uwaterloo.ca/papers/msr2014_mcintosh.pdf) (2014). Lower review coverage and participation went with more post-release defects in Qt, VTK and ITK. Observational.

## 2. Scope and assumptions

**Message:** This is a general baseline for a team of trusted, competent engineers using end-2026 frontier models, and every project adapts it.

**Key points**

- It is a baseline for most projects. No baseline removes the need to adapt it, and choices that belong to the project are marked "per project".
- It is a minimum, not a limit. It states the least a human must do, and anyone may do more: read any code, review any change, look at any finding.
- It assumes frontier models as of end-2026. Findings measured on older models are labelled. Findings about how people behave do not depend on the model.
- **People act in good faith.** Review is not designed to stop an engineer who means harm. Security controls and compliance rules handle that. An agent, and anything it has read, is not assumed to act in good faith.
- **People are competent.** Review does not make up for someone who can't do the job. Competent people still make mistakes, so the position relies on checks and runbooks, not on anyone's careful reading.
- Where these don't hold, the project adapts. A project that takes changes from outside the team can't assume good faith. A team with less experienced members needs another place for the teaching that review used to do. Section 10 has defaults for newer engineers and solo owners.

**Sources**

- Kaufman and Brun, ["Programmers Are Poor and Overconfident Judges of LLM-Generated Assertions"](https://arxiv.org/abs/2607.08885) (July 2026). Competent people misjudge generated output: 74% accuracy on correct assertions, 49% on incorrect ones, with equal confidence.
- Meta, ["Agents Rule of Two"](https://ai.meta.com/blog/practical-ai-agent-security/) (October 2025). Why an agent that reads untrusted input is not trusted.
- Anthropic, ["How the Claude Code team does code review"](https://claude.dev/blog/solving-code-review-at-anthropic/) (October 2026). Only authors on a trusted list get the lighter paths, so author trust is an explicit condition there too. Vendor.

## 3. What human judgment is

**Message:** Human judgment is the set of decisions a person has to make because someone must answer for them, and most of it is exercised once per class of change, not once per change.

**Key points**

- There are five such decisions:
  - **Intent:** what we want and why.
  - **Shape:** how the system is structured.
  - **Proof:** what evidence is enough.
  - **Risk:** what may proceed without a human, and what gets fixed, deferred or left.
  - **Exceptions:** what to do when the rules don't cover the case.
- Humans write the rules and handle what falls outside them. Agents apply the rules.
- How often a human is needed falls as the checks and the models improve. Section 9 covers what stays.

**Sources**

- Addy Osmani, ["Human Judgment Doesn't Leave the Software Factory, It Relocates"](https://www.oreilly.com/radar/human-judgment-doesnt-leave-the-software-factory-it-relocates/) (September 2026). "Keep human judgment upstream on intent, system shape, and the quality bar."
- Christoph Treude, ["Software Engineering After Human Comprehension? Review the Checks Instead of Code"](https://arxiv.org/abs/2612.01434) (December 2026). Humans review specifications, checks and risk acceptance, not each change. He calls it an untested hypothesis.
- Addy Osmani, ["The Intent Debt"](https://addyosmani.com/blog/intent-debt/) (June 2026). Intent "is the one input that still has to originate with a human".
- Birgitta Böckeler, ["Harness engineering for coding agent users"](https://martinfowler.com/articles/harness-engineering.html) (April 2026). The human's job moves to steering through the harness.

## 4. The test for a single change

**Message:** A human is involved by default, and a change goes without one only when it fits a class we authorised and that class's checks pass.

**Key points**

- A human is needed when any of these is true:
  1. The change touches something that always needs one: an irreversible effect, a high-impact domain, a new pattern, or the harness.
  2. It fits no authorised class.
  3. A required proof is red or missing.
  4. The agents can't converge, or they dispute a blocking finding.
  5. Someone asks for one. Anyone may, on any change, without giving a reason.
- Otherwise the agent proceeds, and the change's owner answers for it.
- The change sets the class. Fixed rules decide first. Where they can't tell, a separate classifier model answers narrow, typed questions, and code combines the answers. An uncertain answer goes to a human. The authoring agent's own label counts for nothing.
- A change skips a human because we trust the checks for its class, not because it looks low-risk.
- Every class states five things: what it allows (including the outside sources its agents may read), what it must never touch, which outcome its check proves, how large a change may be, and how a bad merge is noticed and undone. A fixed rule enforces what it must never touch.
- What comes from outside the team is not trusted. If the agent read an outside source its class doesn't list, the change goes to a human. Every dependency upgrade passes fixed security checks.
- Merging without a human removes a safeguard against stolen accounts. Security controls must cover that first.
- Classes widen on evidence and narrow when reverts or incidents rise.

**Sources**

- Treude, ["Review the Checks Instead of Code"](https://arxiv.org/abs/2612.01434). Authorised classes, and deciding the class "from the resulting change rather than the wording of the request or the agent's own classification."
- PagerDuty, ["Before AI Ships Code, Show Me the Receipts"](https://www.pagerduty.com/eng/before-ai-ships-code-show-me-the-receipts/) (July 2026). "Any work not covered by an explicit policy continues to require human review."
- ["Risk-Based Review"](https://aipatternbook.com/risk-based-review), Encyclopedia of Agentic Coding Patterns (October 2026). The three questions: "what breaks if this is wrong, for whom, and how fast can you undo it?" A secondary synthesis of company accounts.
- Vanta, ["Using AI to approve code changes at Vanta"](https://www.vanta.com/resources/using-ai-to-approve-code-changes-at-vanta) (December 2026). Language models only classify, and fixed logic decides. Vendor of compliance tooling.
- Anthropic, ["Our PRs doubled every 45 days"](https://claude.dev/blog/our-prs-doubled-every-45-days/) (December 2026). Its first risk classifier flagged too many safe changes. Vendor.
- Meta, ["Agents Rule of Two"](https://ai.meta.com/blog/practical-ai-agent-security/). An agent that handles untrusted input, reaches sensitive systems and can change state in one session needs supervision.
- [AWS Security Bulletin AWS-2025-015](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/) (July 2025). A badly scoped token let an attacker commit malicious code that shipped in a release.
- TypeSafe, [Jev documentation](https://docs.typesafe.ai/introduction). An example of a fast model that answers typed questions. The page gives no accuracy figures.

## 5. What replaces reading every change

**Message:** Confidence comes from checks the author can't edit, a panel of agent reviewers that can stop a change but never approve one, and a runbook whenever a human is pulled in.

**Key points**

- **A proof is a result the agent could not have produced by cheating.** Tests come in three kinds:
  - Held-out checks are kept where the agent can't see or edit them, and a human reviews them when they are written or changed.
  - Protected checks are the CI configuration, the check definitions and tests a domain owner has marked. Changing them needs a human.
  - Working tests are everything else. The agent changes them freely, and they are not proof on their own.
- **Agent reviewers are a panel of sensors for the authoring agent.**
  - Every change gets at least two reviews, each in a fresh session by a model at least as capable as the author. At least one is a different model where the team has one.
  - Findings go to the authoring agent. Anyone may read them, but no human has to check them unless the author disputes a blocking one or the domain is high-impact. Each is fixed, deferred or rejected against a written bar.
  - A session that did not write the change combines the findings, and rounds are capped.
  - A clean review is necessary, never sufficient.
- **The intent travels with the change.** Nobody has to approve a spec or plan up front. Agent reviewers judge every change against what the owner asked for, in the owner's own words.
- **A human who is pulled in follows a runbook.** It says why the change was flagged, asks first whether the right thing was asked for, and lists the few judgment calls that are theirs to make. Where no check the author can't edit covers the main outcome, it also asks what they checked themselves, in any way they choose. That is the minimum, and they may look further. The answers are the record. It may need a different interface from a pull-request diff.
- The agent's own summary is orientation, not evidence.

**Sources**

- Anthropic, ["How the Claude Code team thinks about verification"](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) (November 2026). "If a change can modify the check that judges it, the check is broken." Vendor.
- Zhao et al., ["SpecBench"](https://arxiv.org/abs/2605.21384) (September 2026). Tests the agent could see overstated quality by 32 to 64 points against held-out tests. Partly read.
- METR, ["Many SWE-bench-Passing PRs Would Not Be Merged into Main"](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) (March 2026). About half of test-passing agent changes would not be merged. Models up to late 2025.
- Song, ["When Does a Second Model Help?"](https://arxiv.org/abs/2610.01471) (October 2026). Two reviews from one model overlapped on 52% of findings, and reviews from different models on 37–46%. A mixed pair matched 56.7% of planted errors, against 42.7% for two same-model reviews. The author notes that model difference and reviewer capability were not separated. Single author, not peer reviewed.
- Xiang et al., ["Cross-Model LLM Code Review"](https://arxiv.org/abs/2607.21656) (July 2026). A weaker model revising a stronger model's drafts lowered their pass rate from 91.4% to 82.8%. Competitive-programming tasks, one pair of models.
- Kumar et al., ["Bigger Isn't Always Better"](https://arxiv.org/abs/2606.15689) (June 2026). Reviewer F1 fell from 0.66 on changes under 10 lines to 0.04 over 150 lines. Mid-2026 models below the frontier, a single prompt without repository context, mostly planted bugs.
- Reddy et al., ["Articulate but Wrong"](https://arxiv.org/abs/2605.21537) (May 2026). Across eleven models, a model endorsed 31.7% of the behaviour-changing errors it had made, from 0% on five models to 100% on one. Legacy Python 2 snippets.
- Pereira et al., ["CR-Bench"](https://arxiv.org/abs/2603.11078) (2026). Reviewers told to find everything show "a low signal-to-noise ratio".
- Anthropic, ["How the Claude Code team does code review"](https://claude.dev/blog/solving-code-review-at-anthropic/). A review loop that ran more than fifty rounds before rounds were capped, and "An agent's approval never counts as a person's."
- Wei et al., ["Second Opinions or Echoes?"](https://arxiv.org/abs/2612.05742) (December 2026). Models from different families made errors two to four times more correlated than human reviewers. The domain is peer review of research papers, not code.
- Fred Hebert, ["Embracing the Code Review Bottleneck"](https://www.honeycomb.io/blog/embracing-code-review-bottleneck) (July 2026). A team reviewed the plan and prompt for every change, then relaxed the rule.
- Birgitta Böckeler, ["Understanding Spec-Driven-Development"](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (October 2025). "I'd rather review code than all these markdown files." Tools and models of that date.
- Ankit Jain, ["Kill the code review theater, keep the review"](https://thenewstack.io/kill-code-review-theater/) (September 2026). Retracts his spec-first proposal: up-front specs "have no feedback loop". Sponsored post.

## 6. How the system's shape is protected

**Message:** Humans own the shape of the system, but not by reading diffs.

**Key points**

- Diff reading misses slow drift, because each change looks fine alone.
- Every structural rule has a guide and a sensor. The guide is a principle for the agent. The sensor is a mechanical check where one is possible, and the agent reviewers where it isn't.
- A human decides each pattern-setting change: a new dependency, module boundary or interface, or a change to a structural rule.
- Humans review the whole system when a trigger fires, not on a calendar. The triggers are a major change, a drift signal crossing its threshold, or a set number of merged changes.
- Findings from that review become new guides and sensors.

**Sources**

- Dex Horthy on the [Heavybit High Leverage podcast](https://www.heavybit.com/library/podcasts/high-leverage/ep-12-the-limits-of-lights-out-coding-with-dexter-horthy) (August 2026). After he stopped reading agent code: "it was easier to rebuild from scratch than it would be to repair everything that was wrong."
- He et al., ["Speed at the Cost of Quality"](https://arxiv.org/abs/2511.04427) and Agarwal et al., ["AI IDEs or Autonomous Agents?"](https://arxiv.org/abs/2601.13597) (2026). Complexity up about 40% and static-analysis warnings up 18–30% after agents were adopted. Open-source projects only, with tools adopted in 2024–25.
- OpenAI, ["Harness engineering"](https://openai.com/index/harness-engineering/) (February 2026). "What we don't yet know is how architectural coherence evolves over years in a fully agent-generated system." Vendor.
- Birgitta Böckeler, ["Harness engineering for coding agent users"](https://martinfowler.com/articles/harness-engineering.html). The split into guides and sensors.
- Rachel Laycock, ["Maybe We Shouldn't Be Reviewing All This Code"](https://martinfowler.com/rachels-ramblings/code-review.html) (September 2026). "We need engineers to understand systems, not diffs."

## 7. Where humans must read code

**Message:** Reading the code is optional, not discouraged. It is required only in high-impact domains and for a small audit sample after merge.

**Key points**

- Nobody has to read code to approve an ordinary change. Anyone may.
- In a high-impact domain a human must read the change itself, in addition to that domain's checks. The list of domains is set per project and kept short.
- The reading is directed. The reader gets the named risks for that domain as questions, and the change is small enough to read or it is split.
- The human reads before seeing what the agent reviewers found, so they don't anchor on it.
- A human re-reviews a random sample of changes that merged without one, after they merge. This is an audit, not an approval.
- The case for a human reader is not that humans catch more. It rests on the cost of a miss, on human mistakes differing from an agent's, and on someone having to answer for this code.

**Sources**

- Braz et al., ["Less is More"](https://arxiv.org/abs/2202.04586) (2022). Asking reviewers to focus on security made them eight times more likely to detect a vulnerability. Human-written code.
- Edmundson et al., ["An Empirical Study on the Effectiveness of Security Code Review"](https://people.eecs.berkeley.edu/~daw/papers/coderev-essos13.pdf) (2013). No reviewer of 30 found all seven planted vulnerabilities.
- Tufano et al., ["Deep Learning-based Code Reviews"](https://arxiv.org/abs/2411.11401) (2025). Reviewers handed an AI review looked where it pointed and found no more high-severity issues. A 2023–24 model.
- Anthropic, ["How the Claude Code team does code review"](https://claude.dev/blog/solving-code-review-at-anthropic/). Two people are required on its top tier.
- InfoQ, ["QCon San Francisco 2026: How to Kill the Code Review"](https://www.infoq.com/news/2026/11/qcon-sf-26-kill-code-review) (November 2026). Ankit Jain's team still reads security, authentication and billing line by line. Vendor, through a conference report.
- Martin Monperrus, ["The End of Code Review"](https://arxiv.org/abs/2606.13175) (June 2026). Even this paper keeps human oversight for security-critical paths.

## 8. Who answers

**Message:** Every change has a named human owner, a sign-off records what that person actually did, and the team understands the system by domain.

**Key points**

- The owner of a change is the person who launched the agent. They answer for what was asked for, for launching it, and for getting it undone or fixed if it goes wrong. For work no person launched, it is the person who set up the automation.
- Every authorised class has an owner, who approves the class and its checks. They answer for whether those are good enough, and for whether the class stays open after a miss.
- A sign-off is a record, not a click. It states the class, the checks that passed, and the runbook answers where a human was pulled in.
- There are no ceremonial approvals. Nobody approves what they lack the information to judge.
- A second person is needed where independence matters: irreversible effects, high-impact domains, and changes to held-out or protected checks, rules or agent permissions. In a low-consequence project the owner may decide on an irreversible effect alone, on the record.
- Compliance comes first. A project agrees the control with its auditor before any change merges without a human. Where a rule requires human approval of every change, the approval stays and rests on the runbook and the evidence, not on reading every line.
- Every domain has an owner who can explain it without asking an agent: what it is for, how it is shaped, what its checks prove and miss, and its code where the domain is high-impact.
- That understanding is tested at the whole-system review. A domain nobody can explain is a finding.
- An agent's explanation is orientation, not understanding. For high-impact code and for incidents, the owner checks it against the code or its behaviour.
- Shared understanding has its own mechanism. Pattern decisions and runbook answers are shared with the team as they happen, and the whole-system review is a team activity.
- Skills are kept up deliberately. People keep doing some hands-on work, especially those newer to the craft.

**Sources**

- Anthropic, ["How the Claude Code team does code review"](https://claude.dev/blog/solving-code-review-at-anthropic/). "A person is accountable for every change that ships, whoever typed it."
- Thoughtworks Technology Radar, ["Human-in-the-loop theater"](https://www.thoughtworks.com/radar/techniques/human-in-the-loop-theater) (November 2026). An approval nobody can evaluate "functions as an accountability sink".
- Derek Neighbors, ["The Human in the Loop Is Not Driving"](https://www.derekneighbors.com/2026/09/23/the-human-in-the-loop-is-not-driving) (September 2026). "Accountability without information is a rubber stamp."
- Farrag and Saber, ["Where Accountability Lives"](https://arxiv.org/abs/2608.15678) (August 2026). In four agentic coding tools the duty to verify is assigned to the user while "nothing records the duty discharged".
- [SLSA v1.2 source requirements](https://slsa.dev/spec/v1.2/source-requirements). Level 4 requires two trusted people.
- PCI Security Standards Council, ["AI Principles"](https://blog.pcisecuritystandards.org/ai-principles-securing-the-use-of-ai-in-payment-environments) (September 2025). AI may give input to an approval decision and should not give the approval.
- [NIST SP 800-218](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218.pdf) (2022). Defines code review as "a person looks directly at the code", and lets each organisation choose code review, automated code analysis, or both.
- Simon Willison, [link post on cognitive debt](https://simonwillison.net/2026/Feb/15/cognitive-debt/) (February 2026). "I no longer have a firm mental model of what they can do and how they work."
- Anthropic, ["How AI assistance impacts the formation of coding skills"](https://www.anthropic.com/research/AI-assistance-coding-skills) (January 2026). The AI-assisted group scored 50% on a follow-up quiz against 67%. Mostly junior engineers using a chat assistant.
- Anthropic, ["How AI is transforming work at Anthropic"](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) (December 2025). Supervising the model needs the coding skills that overuse may erode. Self-report from one employer.

## 9. What stays and what can be retired

**Message:** Five rules hold for any project and any model. Four hold on today's evidence, and a project that retires them on its own evidence becomes a software factory.

**Key points**

- **Structural rules** hold whatever the models can do:
  - intent comes from a person;
  - a named person answers for every change, and is able to;
  - the author can't change what judges it;
  - irreversible effects need a human;
  - compliance applies where it binds.
- **Provisional rules** hold on today's evidence:
  - a human reads high-impact code;
  - a human decides each high-impact change, with a second person;
  - a human decides each pattern-setting change;
  - classes open narrowly, after a shadow period.
- Each provisional rule can be retired on evidence from the project's own history, on the record. For high-impact code the reading goes first and the human decision later, each on its own evidence.
- That evidence covers four things, written down before counting starts: what only the human caught, what got past everyone, how many changes over what period, and what brings the rule back. The project sets the numbers.
- The position does not prohibit a software factory. A factory is a project that has retired the provisional rules.
- The factories that exist keep at least some structural rules. StrongDM protects its checks from the agents, and OpenAI keeps a human at release.
- Accountability limits a factory more than review does. One owner answers for thousands of changes they never saw, and must still be able to understand and change the outcome.

**Sources**

- StrongDM, ["Software Factories And The Agentic Moment"](https://factory.strongdm.ai/) (February 2026). No human-written or human-reviewed code, with scenarios held where the coding agents can't see them. No follow-up has been published.
- OpenAI, ["Harness engineering"](https://openai.com/index/harness-engineering/), and the [Latent Space interview with Ryan Lopopolo](https://swyx.substack.com/p/harness-eng) (April 2026). A greenfield internal product with a human smoke test before release. The team says the agents' end-to-end autonomy there "should not be assumed to generalize without similar investment—at least, not yet".
- Dex Horthy on the [Heavybit High Leverage podcast](https://www.heavybit.com/library/podcasts/high-leverage/ep-12-the-limits-of-lights-out-coding-with-dexter-horthy). A reversal after trying not to read the code.
- Dan Shapiro, ["The Five Levels"](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) (January 2026). The levels that end in the "dark factory".
- Wang and Liu, ["Software Engineering in the Agent Era"](https://arxiv.org/abs/2609.04630) (September 2026). "execution grants no acceptance authority". A theory paper; only the abstract was read.

## 10. How a project gets there

**Message:** Start with a human on every change, and earn each step away from that with the project's own evidence, at a pace set by what a wrong change could do.

**Key points**

- **Consequence sets the pace.** The project's owner rates it with three questions: what breaks if this is wrong, for whom, and how fast can it be undone?
- "Internal" is not a rating. Deploy tooling, CI and anything holding production credentials are internal and high-consequence.
- For low-consequence work the owner may open one wide class on day one and accept weaker evidence, on the record. No other project may, and the allowance ends if the rating rises.
- **The starting point is a human on every change.** A team that signs off everything today is already at the starting point.
- **First make the existing sign-off informed.** Owners, domains, the high-impact list and the runbook come first. Until there are checks the author can't edit, approvers confirm the main outcome themselves. Nothing is removed yet.
- **Measure in shadow, then open one narrow class at a time.** A new class needs its own evidence, not the success of earlier classes.
- **Decide in advance what closes a class,** such as a revert, an incident or an escaped defect.
- **Anyone may ask for a human on any change,** without giving a reason.
- **Newer engineers and solo owners have defaults.** An experienced person goes through a newer engineer's runbook answers with them until they can work alone. A solo owner asks someone outside the project to be the second person, or waits, looks again and records the gap. Neither default has been tested.
- The harness owner keeps the project's version, and it is revisited at the whole-system review.

**Sources**

- Anthropic, ["Our PRs doubled every 45 days"](https://claude.dev/blog/our-prs-doubled-every-45-days/). "Cross-cutting risk classification does not work" as one global policy. Engineers kept asking for human review after it stopped being required.
- Vanta, ["Using AI to approve code changes at Vanta"](https://www.vanta.com/resources/using-ai-to-approve-code-changes-at-vanta). Shadow mode before rollout, auditors briefed first, and a low revert rate that it says reflects narrow scope. Two and a half weeks of data.
- Intercom, ["AI is approving our pull requests"](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe) (April 2026). A 100-change pilot, an auditor engaged before scaling, and any engineer may request a human. It also says most of its largest outages were not caused by product code changes.
- ["Risk-Based Review"](https://aipatternbook.com/risk-based-review). Revert and incident rates "tell you the scheme is failing after it has failed".
- Anthropic, ["How the Claude Code team does code review"](https://claude.dev/blog/solving-code-review-at-anthropic/). "We don't yet have circuit breakers that tighten approval when those numbers move".
- [AWS Security Bulletin AWS-2025-015](https://aws.amazon.com/security/security-bulletins/AWS-2025-015/) (July 2025). A compromise that came through a token in a build configuration, which is internal tooling.

## 11. A worked example

**Message:** An ordinary change can merge without a human because its class is well defined. A high-impact change gets two people, a runbook and a reading.

**Key points**

Both changes are invented, to show the system at work. This is one slide.

| Step | Ordinary: make the monthly report load faster | High-impact: change how partial refunds are calculated |
|---|---|---|
| **Intent** | The owner writes: "Load in under two seconds. The figures must not change." | The owner writes: "Refund only the items returned, including their share of the discount." |
| **What the change triggers** | It fits an authorised class: speed-ups to report pages, under 100 lines, never touching stored data. | Payments is on the high-impact list, so a human decides. |
| **Checks** | A check the agent can't edit compares the figures with known reports and times the page. | The payments checks run, including ones the agent can't see. |
| **Agent review** | Two reviews. One finds that an empty month fails, and the agent fixes it. | Two reviews. The agent fixes one finding and defers another. |
| **Human** | None needed. Anyone may still read it or ask for one. | The owner and a second person use the runbook. Was this the right thing to ask for? Can a refund exceed what was paid? What happens if it runs twice? They read the code, then judge the deferred finding. |
| **Record** | The class, the checks that passed, and that no human was involved. | Why it was flagged, who decided, and their answers. |
| **After merge** | Staged rollout, with a tested revert. It may be picked for the audit sample. | Staged rollout, with a tested revert. |
| **Who answers** | The change's owner for the change. The class owner for the class and its checks. | The change's owner, with the second person's answers on the record. |

**Sources**

- None. The example is made up, and its numbers are placeholders.

## 12. Limits

**Message:** The position is reasoned from evidence about its parts. Nobody has measured the whole.

**Key points**

- Nobody has measured this combination of practices. Treude calls his version an untested hypothesis, and every account of a rollout comes from the organisation that built the system.
- Some of the evidence depends on what models could do when it was measured: reviewer scores by change size, the share of test-passing changes that would not be merged, and the spec-tool trial. Evidence about people, such as anchoring, overconfidence and silent approvals, does not.
- Nothing compares directed human reading of agent-written code with strong checks alone. End-2026 models may find more vulnerabilities than human readers.
- Several models are not several independent opinions. In the one study that measured it, on reviews of research papers, their errors were two to four times more correlated than human reviewers' errors.
- No framework read accepts an agent's review as a required human approval. No audit firm has published a position, and several standards were not read at source.
- The skill studies cover juniors and students using chat assistants. Nobody has followed experienced engineers using agents over time.
- Nobody has tested what evidence is enough to retire a provisional rule. The position names what to measure, and each project sets its own numbers.

**Sources**

- Treude, ["Review the Checks Instead of Code"](https://arxiv.org/abs/2612.01434). States its own central claim as an untested hypothesis.
- ["Risk-Based Review"](https://aipatternbook.com/risk-based-review). "The evidence base is thin. Every public account of this pattern comes from the organization that built the system".
- Wei et al., ["Second Opinions or Echoes?"](https://arxiv.org/abs/2612.05742). Correlated errors across model families.
- `sources/evidence.md`, section 7. The compliance texts, with what was and was not read at source.

## 13. The ask

**Message:** Adopt informed sign-off now, and pilot one narrow class of change without a human.

**Key points**

- **Adopt now: informed sign-off.** Humans still approve every change.
  - Name an owner for each domain.
  - List the high-impact domains, and keep the list short.
  - Use the runbook, and record the answers.
- **Pilot: one narrow class.**
  - Measure today's revert and escaped-defect rates first.
  - Write down the five things the class must state, and what result would open it or close it.
  - Check the compliance rules and the security controls before anything merges without a human.
  - Run it in shadow while humans still decide. Open it only if the evidence holds.
  - Bring the results back to the team, whatever they show.
- **What we are not asking.** Nobody has to stop reading code, and nobody is asked to adopt the rest of the position yet.
- The first part is worth doing even if the pilot fails.

**Sources**

- Vanta, ["Using AI to approve code changes at Vanta"](https://www.vanta.com/resources/using-ai-to-approve-code-changes-at-vanta). Shadow mode before rollout.
- Intercom, ["AI is approving our pull requests"](https://www.intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe). A 100-change pilot, with the auditor engaged before scaling.

---

## Where each section comes from in `position.md`

| Presentation section | `position.md` |
|---|---|
| 1. The problem | Why review has to change; sections 1 and 6 ("Why") |
| 2. Scope and assumptions | Scope |
| 3. What human judgment is | The position in brief |
| 4. The test for a single change | The position in brief; section 3 |
| 5. What replaces reading every change | Sections 2, 5 and 8; the runbook in section 4 |
| 6. How the system's shape is protected | Section 1 |
| 7. Where humans must read code | Section 4; the audit sample in section 9 |
| 8. Who answers | Sections 6 and 7 |
| 9. What stays and what can be retired | Section 9 |
| 10. How a project gets there | Section 9 |
| 11. A worked example | Invented; follows sections 3 to 6 |
| 12. Limits | "Known limits and open details" in every section |
| 13. The ask | Section 9 |

## About the sources

**Where the notes are**

- `sources/review-positions.md`: who holds which position on human review, and what companies do. 71 sources.
- `sources/human-judgment.md`: what judgment is, when a human is needed, and the human-factors research. 64 sources.
- `sources/evidence.md`: the measured evidence, the incidents and the compliance texts.
- `sources/before-the-code.md`: specs, plans and briefs.

**How far to trust them**

- Most web pages were read through a tool that summarises a page and returns short quotes. The quotes in this outline were matched against the original pages and documents on 23 December 2026. The figures and paraphrases were not all rechecked.
- Long papers were searched for key passages, not read end to end.
- Each entry in the notes says whether the source was read, partly read or not verified, and whether its author sells something related.
- Many of the company accounts come from vendors of the tools they describe: Anthropic, OpenAI, Vanta, GitHub and Aviator.

**Claims to leave out**

`sources/evidence.md` section 9.1 lists widely repeated figures that the evidence does not support as usually stated. The ones most likely to come up:

- "AI code has 1.7 times more issues." This is from a review-tool vendor, and authorship was guessed.
- "45% of AI-generated code is vulnerable." This is a benchmark task rate, not a share of real code.
- "AI makes developers 19% slower." The authors' own 2026 update says not to read it as current.
- "Review 200 to 400 lines at a time." This is from a vendor's study of one team.
- "Code review does not find bugs." True of the share of comments, but it says nothing about the bugs review deters.

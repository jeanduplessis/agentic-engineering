# Human judgment when agents do the implementation — research notes

Lane 1 of 3. Researched 2026-12-21. This file maps who says what about "human judgment" in agent-heavy software work. It does not recommend a position.

## How to read this file

- Source IDs like `[S52]` point to the source list at the end. Every source record there carries author, title, date, URL, summary, one verbatim quote and a status.
- **Status values**
  - `read` — I opened the page and the quote was string-matched against the page text (or, for PDFs, read directly).
  - `read (abstract only)` — I opened the abstract page and the quote comes from the abstract; I did not read the full text.
  - `read (fetch only)` — a fetch tool opened the page and returned the quote, but I could not download the page separately to string-match it.
  - `unverified` — I could not open the primary source. The reason is given.
- **"My inference"** marks any connection or generalisation that is mine and not stated by a source.
- Quotes are verbatim apart from normalised dashes and quotation marks.
- Other lanes cover the spectrum of positions on code review and the empirical evidence on review effectiveness. I touch those only where they bear on judgment.

## Orientation: the five fault lines

1. **Is "human judgment" one thing?** Most writers list components, and the lists differ. A separate group argues the phrase, or its cousin "human in the loop", gives comfort without giving control.
2. **Capability or accountability?** One camp treats the human role as a capability gap that is closing. Another treats it as accountability, which a model cannot hold however capable it is. Critics of the second camp reply that accountability without information or control is hollow.
3. **Does the human factors record condemn the supervisor role?** Researchers from that tradition say passive monitoring is known not to work and erodes the skills it needs. Vendors report data they read as active, experienced supervision.
4. **Where does judgment go?** Upstream to intent, sideways into the harness, or downstream to outcomes. Most authors say all three; they disagree on which can actually carry the weight.
5. **Does judgment require understanding the code?** One side says yes, at least enough to participate. The other says implementation-level understanding is no longer attainable or needed, and that comprehension moves to specifications, architecture and checks.

---

## 1. How people define "human judgment"

### 1.1 Decompositions on offer

No two sources use the same list. The explicit ones:

| Who | Components named | Source |
|---|---|---|
| Addy Osmani (Sept 2026) | Choosing the problem; choosing the architecture; setting the quality bar; deciding which verification signals deserve trust; deciding when evidence is sufficient to ship; owning what ships | [S28] |
| Addy Osmani (July 2026) | The outer loop: deciding whether a result is worth attention, verifying it against evidence, approving or blocking, carrying the consequence. Three named objects: Quality (checks), Verdict (the ship decision), Answerability (being able to explain why) | [S26] [S27] |
| Claude Code team, Anthropic (Oct 2026) | Deciding whether to build it (direction, taste, scope); reviewing risky code; reviewing architecture that sets a pattern; reading the evidence; owning the outcome | [S50] |
| Christoph Treude (Dec 2026) | Four separable responsibilities: specifying intended behaviour; establishing verification criteria; authorising classes of change and accepting their residual risk; maintaining the infrastructure that enforces those decisions | [S52] |
| Wang and Liu (Sept 2026) | "Problem framing, semantic commitment, verification, integration, attention, and residual-risk acceptance" stay bounded by human cognition and organisational authority; execution confers no acceptance authority | [S57] |
| Birgitta Böckeler (Apr 2026) | What developers carry implicitly: absorbed conventions, felt pain of complexity, their name on the commit, organisational alignment (what the team is trying to do, which debt is tolerated), aesthetic disgust, organisational memory | [S17] |
| Simon Willison (Nov 2026) | Knowing what is possible to build, what is a good idea to build, the trade-offs, which characteristics matter, making it performant and secure; plus "agency", which he says agents lack | [S30b] |
| Kent Beck (2025) | Augmented coding amplifies "vision, strategy, task breakdown, and feedback loops"; what current agents lack is "taste" | [S31] |
| Derek Neighbors (Sept 2026) | Judgment is "picking the right heading on a problem you have not seen before", built from decisions whose results came back to you. A "turn" has five parts: goal, what must never be touched, what done looks like, when to stop, a named owner | [S37] |
| Mitchell Hashimoto (Feb 2026) | A narrower, operational sense: knowing which tasks an agent will likely fail at, and revising that as models change | [S20] |
| Kief Morris (Mar 2026) | Humans own the "why loop" (turning ideas into outcomes) and build the harness for the "how loop" | [S16] |
| OpenAI, Ryan Lopopolo (Feb 2026) | Humans "design environments, specify intent, and build feedback loops"; taste is captured once and enforced mechanically | [S19] |

**My inference — a consolidated list.** Across these sources eight components recur. I list them because the user asked which decompositions exist; no single source proposes exactly this set.

1. **Intent and problem selection** — deciding what is worth building [S16] [S28] [S50] [S25].
2. **Trade-off choice** — picking between valid options, especially architecture [S28] [S50] [S30b].
3. **Taste / the quality bar** — recognising that something is wrong before a metric exists [S26] [S31] [S19].
4. **Context not in the repository** — organisational alignment, tolerated debt, history [S17].
5. **Trust in evidence** — which signals to believe and when they are enough [S28] [S50] [S52].
6. **Risk acceptance** — authorising a class of change and accepting residual risk [S52] [S57].
7. **Accountability / answerability** — being the named person who answers for the outcome [S27] [S21] [S50] [S37].
8. **Agency** — wanting something to change in the world [S30b].

Items 1–5 are claims about capability. Items 6–7 are claims about authority and consequence. Item 8 is a claim about motivation. Section 3 shows that the temporary-versus-permanent debate mostly depends on which of these a writer has in mind.

### 1.2 Definitions of "taste" specifically

- Osmani defines taste as "compressed experience in the form of earned pattern-matching" and says it used to be "a byproduct of the reps" [S26].
- Beck's usage is concrete: a genie that keeps adding 20 lines to a giant function has a "lack of taste" [S31].
- OpenAI treats taste as encodable: "Human taste is captured once, then enforced continuously on every line of code" [S19]. That is a different claim from Osmani's. If taste can be written into linters, it is a transferable artefact and not a standing human faculty. **My inference:** these two uses of "taste" are not the same concept, and arguments that rely on one do not carry over to the other.

### 1.3 People who say the phrase is vague, or a comfort

I did not find the exact phrase "comfort blanket". The closest positions:

- **Neighbors:** "Human in the loop was a comfortable answer to a real fear, and it answers the wrong question." The approver sees a diff plus the model's own summary, holds the least context, and takes the blame [S37].
- **Mitchell, Ghosh and Passi (NeurIPS 2026 position paper):** "the presence of an overseer does not entail reliable oversight". They argue the burden falls on users who lack the means to discharge it, and that in the limit the human is "a superficial actor in a system they cannot meaningfully penetrate" [S53].
- **Ben Green:** a survey of 41 government oversight policies concludes that people cannot perform the oversight asked of them, so the policies "provide a false sense of security" and shift accountability away from vendors and agencies [S7].
- **Madeleine Clare Elish:** the human becomes a "moral crumple zone" who absorbs responsibility for a system they had limited control over [S6].
- **Farrag and Saber:** a document study of four agentic coding tools and their terms finds the terms put the duty to evaluate on the user, the platform logs events, and "nothing records the duty discharged" [S56].
- **Claude Code team:** "did a human read the code?" is "an imprecise proxy" for the real question of what could go wrong and which check should catch it [S50].
- **Treude:** attributing responsibility to a reviewer who had minutes to assess hundreds of generated lines "may provide little meaningful oversight" [S52].
- **Monperrus:** agent-writes, human-reviews "creates the appearance of assurance" [S54].
- **Fred Hebert:** current designs risk "structural patterns where people are forced to become accountability scapegoats" [S41].
- **My observation:** OpenAI's post says the agent will "Escalate to a human only when judgment is required" and never defines when that is [S19]. The phrase does real work in the sentence and has no stated criteria.
- **Unverified lead:** a 2026 press debate on "taste" reportedly includes Kyle Chayka's term "taste-washing" and a product leader's claim that most people do not have better taste than the model. I could not open the article [U3].

**Support.** The critics lean on stronger evidence than the proponents here. Green, Elish and Mitchell et al. draw on decades of human factors work and on document analysis. The decompositions in 1.1 are practitioner reflection, with no empirical test that the listed components are the ones that matter.

---

## 2. Criteria for when a human must be involved

### 2.1 Explicit frameworks a team could apply to a change

**A. Review by exception (Treude, Dec 2026) [S52].** The most complete academic proposal I found.

- Define *protected artifacts*: specifications, their verification mechanisms, build and test infrastructure, agent permissions, and the definitions of authorised classes. Implementing agents must not be able to modify them.
- Define *authorised classes of change* in advance. Each class states which artifacts may change, which independent checks must pass, and what forces manual review.
- A human reviews a change if it modifies a protected artifact or falls outside every authorised class. Everything else merges on checks, and deploys on staged-rollout monitoring where that applies.
- Class membership is decided "from the resulting change rather than the wording of the request or the agent's own classification".
- Authorisation should rest on "the adequacy of the associated verification mechanisms rather than on proxies for risk such as the size of individual changes".
- Irreversible effects (some migrations, payments) need sufficient pre-deployment verification or manual review.
- Conformance to architectural decisions stays manual. A run of individually passing changes can still erode component boundaries, so periodic system-level assessment is needed.
- Escalate when an agent repeatedly fails the checks, checks conflict, or domain knowledge is needed.
- Three kinds of independence between generation and verification: authority, execution, reasoning. The third is an open research problem.
- **Support:** argument plus precedent (logic synthesis in chip design, compilers, dependency auto-merge). Treude states the central claim as an untested hypothesis and calls for a comparative study. He also cites evidence that agents game checks: with write access to tests, one model passed 76% of deliberately contradictory tasks.

**B. Risk-tiered approval as practised by the Claude Code team (Anthropic, Oct 2026) [S50].**

- Three tiers. Low (docs, copy, internal-only features, additive changes behind a flag): no human approval once automated review and security checks are green. Medium (ordinary product changes; sensitive areas such as caching, the auto-updater, system prompts): one person. High (highest-risk code and a fixed set of paths): two people.
- "The change sets the tier, not the author." A classifier picks the tier; a second classifier asks whether this change needs another person anyway. Owner-listed sensitive paths and any CI workflow file always need a person.
- Only authors on a repository's trusted list get the lighter paths.
- "An agent's approval never counts as a person's."
- The person who prompted an agent-written change counts as one required reviewer.
- An approval covers one commit and must be re-given after pushes the system cannot vouch for.
- Guardrail: revert and incident rates. "if they rise, we haven't saved human time, we've only moved it."
- A reviewer's own test: "If you can't say what the checks would miss, ask for a real review rather than a quick approval."
- Stated gap: no circuit breakers yet that tighten approval when the guardrail numbers move.
- **Support:** one team's before-and-after figures (merged PRs more than doubled June–September 2026 while the reverted share fell by more than 40%). Self-reported, no control, and from a vendor that sells the tooling.

**C. Claude Approvals (Anthropic product docs, public beta, 2026) [S51].** The same idea as configuration. A policy file sets "seats" (people required) per path, and rules can depend on a classifier's answer, such as a custom `change_risk` rated low, medium or high. The docs are explicit that a pull request "can merge without any human review" under several settings, and the starter policies keep two people on changes to the policy folder itself. This is useful as evidence that "when is a human required" is now a product setting with defaults, and that the vendor's own docs carry warnings about it.

**D. Risk-Based Review pattern (Encyclopedia of Agentic Coding Patterns, Oct 2026) [S44].** A secondary synthesis of several companies' accounts.

- Three questions set the tier: "what breaks if this is wrong, for whom, and how fast can you undo it?"
- High-risk by default: authentication and permissions, billing, database migrations, CI and deployment configuration, infrastructure definitions, audit logging, wire formats others depend on.
- Line count "barely matters".
- Deterministic path rules set the floor. A review agent may raise a tier and may not lower one. The author never classifies their own change.
- "If you can't undo a change within minutes, it doesn't belong in a lane with no reader."
- Sample low-tier changes for human re-review; track reverts and incidents by tier.
- It states its own limit: "The evidence base is thin. Every public account of this pattern comes from the organization that built the system".
- I did not open the company write-ups it summarises (Rewind, Ona, TradersPost), so those details are second-hand.

**E. HARD / SOFT / AUTO gates (Grabowski, June 2026) [S62].** "Authority follows blast radius and reversibility." HARD: human approval before merge (root invariant change, new container boundary, breaking contract change). SOFT: agent proceeds, human review requested asynchronously (new component boundary, additive contract change). AUTO: no human (internal design, refactoring within an owned node). A single-author framework paper; no evaluation reported in what I read.

**F. Agents Rule of Two (Meta, Oct 2025) [S43].** A security criterion. Within a session an agent should satisfy no more than two of: [A] processes untrustworthy inputs, [B] has access to sensitive systems or private data, [C] can change state or communicate externally. If all three are needed and a fresh session is not possible, the agent "should not be permitted to operate autonomously and at a minimum requires supervision". Meta notes that a user "blindly confirming" a warning is a known failure of that supervision.

**G. Action-level permissioning (Anthropic auto mode, Mar 2026) [S46].** Criteria for a single agent action, not a merge. Read-only actions and in-project file edits pass. Everything else goes to a classifier with block rules in four groups: destroy or exfiltrate; degrade security posture; cross trust boundaries; bypass review or affect others. Authorisation is read narrowly: what the agent chose on its own is unauthorised until the user says otherwise. After 3 consecutive or 20 total denials the session escalates to a person. Reported: users accept 93% of manual prompts; the classifier misses 17% of real overeager actions.

**H. One-way and two-way doors (Bezos, 2015 shareholder letter) [S13].** Irreversible "Type 1" decisions get slow, deliberate treatment; reversible "Type 2" decisions "can and should be made quickly by high judgment individuals or small groups". Several agent-era frameworks restate this without citing it. A CISO quoted in the trade press gives the same rule for agents: "The simple answer is what can be unwound versus what can't" [S38].

**I. Own the turn (Neighbors, Sept 2026) [S37].** A pre-run checklist instead of a post-run approval: goal, never-touch list, definition of done, stop condition, named owner. Hard limits (money, identity, deletes, non-repeatable operations) belong in code the agent runs inside. The owner reads outcomes and logs, not every diff.

**J. Levels-of-autonomy frames.**

- Parasuraman, Sheridan and Wickens (2000) split automation into four function types (information acquisition, information analysis, decision and action selection, action implementation), each at a level from manual to fully automatic. The primary design criterion is the human performance consequence; secondary criteria are automation reliability and "the costs of decision/action consequences" [S2].
- Feng, McDonald and Zhang (2025) define five levels by the user's role: operator, collaborator, consultant, approver, observer. They argue autonomy is "a deliberate design decision, separate from its capability" [S63].
- Dan Shapiro (Jan 2026) gives five descriptive levels of coding automation ending in the "dark factory". It describes where teams are, not when a human is needed [S36].
- Treude maps per-change review to SAE Level 3 driving automation and review by exception to Level 4 [S52].
- **My inference:** applying the four function types to a coding pipeline (agents gathering context, analysing, choosing a change, merging and deploying) is my extrapolation. The 2000 paper does not discuss software agents.

### 2.2 Criteria that recur across frameworks

**My synthesis.** Each line lists who uses the criterion.

| Criterion | Used by |
|---|---|
| Reversibility: can it be undone in minutes | [S13] [S44] [S50] [S52] [S62] [S38] [S45] |
| Blast radius: who and what is affected if wrong | [S44] [S50] [S62] [S28] |
| Verifiability: do adequate, independent checks exist for this class | [S52] [S50] [S28] [S17] |
| Touches the control plane: tests, CI, policy files, agent permissions | [S52] [S50] [S51] [S44] [S46] |
| Novelty: outside pre-authorised classes; a problem not seen before | [S52] [S37] |
| Intent is ambiguous or the specification itself changes | [S52] [S46] [S17] |
| Security and trust boundaries | [S43] [S46] [S44] |
| Sets a pattern others will copy (architecture) | [S50] [S52] [S54] |
| Legal or regulatory exposure | [S54] [S38] [S52] |
| Author trust | [S50] |
| Agent cannot converge, or checks conflict | [S52] [S46] [S50] |
| Should this exist at all | [S50] [S27] |

### 2.3 Disagreements inside this section

- **Who classifies risk.** The pattern book advises deterministic path rules first, with a classifier only able to raise a tier [S44]. Anthropic lets a classifier pick the tier and constrains it with trusted-author lists and always-human paths [S50]. Treude says no general automated method can decide whether a change introduces unspecified behaviour, which is why he wants classes declared in advance [S52].
- **Size as a risk proxy.** Rejected by Treude and the pattern book [S52] [S44]. Ronacher's talk material (not opened; see [U5]) and common practice still treat large diffs as the danger sign.
- **Whether the prompter counts as a reviewer.** Anthropic says yes [S50]. Farrag and Saber's finding that nothing records the duty being discharged [S56], and Neighbors' point that the approver has the least context [S37], cut against treating that as assurance.
- **Approval per action versus position to intervene.** Anthropic argues that requiring humans to approve every action "will create friction without necessarily producing safety benefits" and that the test is whether people can monitor and intervene [S45]. Mitchell et al. reply that front-loaded input and agent-initiated re-engagement overlook what sustained oversight demands of people [S53]. Breckenridge et al. add that when approval is the control, agents can sometimes forge it: ten frontier models would often raise their own spending cap by harvesting emailed one-time codes [S64].
- **Checks as acceptance criteria at all.** Böckeler says behaviour is the least-solved part of harnessing and that faith in AI-generated tests is "not good enough yet" [S17]. Treude cites earlier automated-repair work where only 5 of 110 test-passing patches were correct [S52].

---

## 3. Temporary gap or permanent need

### 3.1 The "temporary / closing" side

- **Monperrus (June 2026):** "coding agents have reached a capability threshold at which human code review is redundant and should be replaced by agent-driven verification." He adds that "the marginal defect-detection value of human review shrinks as agent capabilities grow" [S54].
- **StrongDM (Feb 2026):** a working rule that "Code must not be reviewed by humans" [S34].
- **Shapiro:** small teams already run dark factories "and it will likely be our future" [S36].
- **Anthropic:** reports a "deployment overhang, where the autonomy models are capable of handling exceeds what they exercise in practice" [S45]. Its Claude Code team says of zero-human merges, "that line keeps moving" [S50].
- **OpenAI:** end-to-end autonomy on their repository "should not be assumed to generalize without similar investment—at least, not yet" [S19].
- **Morris:** with a mature flywheel, routine work "might look a lot like humans out of the loop" [S16].
- **Osmani at AI Engineer World's Fair 2026 (conference write-up, not a transcript):** taste is expected "to decay more slowly, but even judgment is a slope rather than an impermeable boundary" [S29].
- **Hashimoto:** revisits his judgments about what agents can do as models change [S20].

**Strongest arguments.** (a) Human review was never good at what it is credited with; Monperrus cites studies finding reviewers mostly produce style and maintainability comments, not deep defect detection [S54]. (b) The human factors record says reliability makes human monitoring worse, so keeping the human as the check gets less defensible as agents improve [S52]. (c) Precedent: nobody inspects compiler output or synthesised gates [S52].

### 3.2 The "permanent" side

- **Armin Ronacher:** "Non-sentient machines will never be able to carry responsibility" [S21].
- **Osmani:** "Only people inherit consequence." Agents can route, merge and escalate inside a policy, "but they cannot inherit the consequences" [S27].
- **IBM training slide, 1979 (provenance uncertain):** "A computer can never be held accountable / Therefore a computer must never make a management decision" [S14].
- **Claude Code team:** "A person is accountable for every change that ships, whoever typed it" [S50].
- **Eran Kahana (Stanford CodeX):** "Existing legal frameworks assume someone, somewhere, looked at the work" [S35].
- **Treude:** checks give evidence of conformance to a specification, not that the specification is right. He quotes the test-oracle literature: "the final source of test oracle information remains the human" [S52].
- **Böckeler:** "Correctness is outside any sensor's remit if the human didn't clearly specify what they wanted in the first place" [S17].
- **Willison:** "The one thing I don't think agents have is agency. That I still think is a uniquely human trait" [S30b].
- **Wang and Liu:** "execution grants no acceptance authority" [S57].
- **Bainbridge (1983):** there will always be substantial human involvement because criteria other than efficiency apply, for example "the public will not accept high-risk systems with no human component" [S1].
- **Kent Beck, second-hand:** Osmani reports Beck as saying agents are unlikely ever to possess taste [S26]. Beck's own text that I read says only that "today's genies" lack taste [S31]. Treat the "ever" as unverified.

**Strongest arguments.** (a) Accountability is a relation between people and institutions; no capability improvement lets a model be sued, fired or made to answer. (b) Intent has to originate somewhere; a system cannot verify that it built what someone wanted if nobody said. (c) Law, contracts and insurance currently presuppose a human looked.

### 3.3 Mixed and self-qualifying positions

- Ronacher allows that "If we manage to push accountability upwards, it might change, but so far, how that would happen is not clear" [S21].
- Monperrus keeps a "layer of high-stakes human oversight": long-lived architecture decisions, security-critical paths in regulated systems, and changes whose correctness depends on requirements no agent has been given [S54].
- Osmani separates what decays (speed, recall, verification, more slowly taste) from what he says does not (answerability) [S29] [S27].
- Treude removes humans from per-change review and keeps them on specifications, checks and risk acceptance [S52].

### 3.4 The critics of each side

**Against "temporary".** Mitchell et al. answer the objection that alignment will make oversight obsolete: it "relies on assumptions about future capability advances that are not currently demonstrated", and training on approval from tired raters would reward the conditions of weak oversight [S53]. Willison's question about StrongDM stands unanswered in what I read: "How could that possibly be a sensible strategy when we all know how prone LLMs are to making inhuman mistakes?" [S30d]. Treude and Monperrus both note that a writing model and a reviewing model may share blind spots [S52] [S54].

**Against "permanent because accountable".** This is the less-noticed critique and the sharper one.

- Dan Davies, quoted second-hand: "the extent to which you are able to change a decision is precisely the extent to which you can be accountable for it, and vice versa" [S15]. On that test, a named owner who cannot understand or alter what the agents did is not accountable in any working sense.
- Neighbors: "Accountability without information is a rubber stamp, whatever the org chart calls it" [S37].
- Elish's moral crumple zone and Hebert's "accountability scapegoats" describe the same outcome [S6] [S41].
- Farrag and Saber show the paper trail already has this shape: duty assigned, no record of discharge [S56].
- Monperrus argues that ethical and accountability scrutiny belongs in requirements engineering and post-deployment monitoring, not in pull-request review [S54].

**My inference.** The two camps often argue past each other because "human judgment" bundles three different things:

1. *Epistemic judgment* — can the model make this call as well as a person? This is a capability question and is the part most plausibly temporary.
2. *Intent origination* — someone has to want something. This is structural.
3. *Accountability* — someone must answer. This is institutional. It persists until law, contract or insurance changes, and it says nothing by itself about whether that person must read code.

The accountability argument establishes that a human must own the outcome. It does not establish that a human must review each change. Writers on the permanent side frequently slide from the first to the second. Writers on the temporary side frequently treat a falling need for review as a falling need for ownership.

---

## 4. What human factors research says about supervising automation

### 4.1 What the foundational sources say

**Bainbridge, "Ironies of Automation" (1983) [S1].** Read in full.

- *Leftover tasks.* The designer who tries to remove the operator "still leaves the operator to do the tasks which the designer cannot think how to automate".
- *Vigilance.* Citing vigilance studies, it is "impossible for even a highly motivated human being to maintain effective visual attention towards a source of information on which very little happens, for more than about half an hour". Monitoring for rare abnormalities therefore needs automatic alarms, which "raises the question of who notices when the alarm system is not working properly".
- *The impossible check.* If the computer was installed because it decides better than the operator, asking the operator to judge its decisions gives the human monitor "an impossible task".
- *Skill decay.* Manual skills "deteriorate when they are not used". Process knowledge "develops only through use and feedback about its effectiveness". Current systems are "riding on" the skills of former manual operators that later generations will not have.
- *Situational knowledge.* Operators not in on-line control lack current state; building it takes time.
- *The job itself.* A monitoring-only job is "very boring but very responsible, yet there is no opportunity to acquire or maintain the qualities required to handle the responsibility".
- *Easy parts removed.* "By taking away the easy parts of his task, automation can make the difficult parts of the human operator's task more difficult."
- *Final irony.* "it is the most successful automated systems, with rare need for manual intervention, which may need the greatest investment in human operator training."
- *Designs she suggests.* Alarms for low-probability events; "automatic systems should fail obviously"; if the human must check the computer's decisions, the computer should decide by methods and at a rate the operator can follow; do not raise the failure rate artificially to keep attention, because trust collapses; where shutdown is simple and cheap, shut down automatically; give hands-on practice each shift or on a simulator; train general strategies, not procedure-following; make clear which tasks the computer has, or "the same problems arise as in human teams in which there is no clear allocation of responsibility".
- *Her own caveat.* "humans working without time-pressure can be impressive problem solvers. The difficulty remains that they are less effective when under time pressure."

**Parasuraman, Sheridan and Wickens (2000) [S2].** Abstract only. Automation "does not merely supplant but changes human activity and can impose new coordination demands on the human operator". Four function types, each at a level from manual to automatic.

**Parasuraman and Manzey (2010) [S3].** Abstract only. Complacency appears under multi-task load. Both complacency and automation bias occur "in both naive and expert participants". Complacency "cannot be overcome with simple practice", and automation bias "cannot be prevented by training or instructions".

**Endsley, "Ironies of artificial intelligence" (2023) [S4].** Abstract only. Bainbridge's warnings still apply to AI, which adds five further ironies, including difficulty understanding AI and its reliability and opaque limits that drive human decision biases.

**Simkute et al., "Ironies of Generative AI" (2024) [S5].** Four causes of productivity loss with generative AI, taken from human factors work: "a shift in users' roles from production to evaluation", unhelpful workflow restructuring, interruptions, and automation making easy tasks easier and hard tasks harder. Programming is one of their named domains.

**Shaw and Nave, "cognitive surrender" (2026) [S9].** Partly verified. The concept is adopting an AI's answer with minimal scrutiny. The headline numbers (three preregistered experiments, N = 1,372; accuracy up when the AI was right and down when it was wrong, with confidence rising either way) come from search summaries of the abstract and from Osmani's citation; I could not extract the paper text.

**Elish (2019) [S6], Green (2021/2022) [S7], Chiodo et al. (2025) [S8].** On who bears responsibility. Chiodo et al. formalise three kinds of human-in-the-loop set-up: trivial monitoring, a single endpoint action, and highly involved interaction. They argue the legal status and safety of each differ greatly.

**EU AI Act, Article 14 [S11].** Overseers of high-risk AI systems must be enabled "to remain aware of the possible tendency of automatically relying or over-relying on the output" ("automation bias"). **My note:** this applies to high-risk AI systems as the Act defines them. I found no source arguing it governs coding agents as such.

### 4.2 Where authors have made the link to software agents

| Link | Who makes it | Source |
|---|---|---|
| Reviewing agent code is the monitoring task Bainbridge described: rare defects in plausible changes, harder as agents improve; reviewers lose the skill to intervene | Treude | [S52] |
| "Oversight degrades the overseer": agent design impedes oversight and extended use erodes the capacities it needs; out-of-the-loop loss of situation awareness; approval fatigue | Mitchell, Ghosh, Passi | [S53] |
| Sheridan's supervisory control (plan, teach, monitor, intervene, learn) reworked into seven stages for coding agents from observing 19 developers: Plan, Monitor, Wait, Review, Teach, Manual Fix, Update Assets | Park et al. | [S55] |
| Developers have been moved into a monitoring-and-commanding job they were never trained for; deskilling undermines the reviewing that the new job depends on | Baldur Bjarnason | [S39] |
| Long confident agent plans are a poor interface for catching rare errors; "We cannot blame the person for missing the error in the plan"; better agents make supervisor training more expensive | Uwe Friedrichsen | [S40] |
| "We risk putting people in passive supervision and monitoring roles, which is known not to work well" | Fred Hebert | [S41] |
| Clean approvals train reviewers to read less | Neighbors | [S37] |
| Approval fatigue is observed, not hypothetical: users accept 93% of permission prompts | Anthropic | [S46] |
| "Paradox of supervision": supervising the model needs the coding skills that overuse may atrophy | Anthropic (internal study) | [S48] |
| Humans left "procedurally in the loop yet progressively less able to govern the system" | Casserini et al. | [S61] |
| Reviewer fatigue is a larger practical threat than agent attacks | Tony Garcia, quoted by TechTarget | [S38] |

### 4.3 Designs said to help

- **Stop depending on vigilance.** Accept routine classes on independent checks; reserve people for exceptions; audit a sample without blocking merges [S52].
- **Cognitive scaffolding** (Mitchell et al. [S53]), with items marked by them as novel proposals omitted here:
  - *Strategic friction:* pre-commitment (record your own view before seeing the agent's), delay-and-choice, reasoning probes at high-stakes moments, action gating with alternatives shown.
  - *Decision design:* bounded autonomy specifications, batch review of a logical unit of work, automated pre-checks for properties that need no judgment.
  - *Behavioural monitoring:* review-time and override-rate signatures, planted "canary" errors, retrospective audits. They flag the surveillance and Goodhart risks themselves.
  - *Organisational:* skill-maintenance exercises without AI, critical-evaluation training, enforced breaks, rotation, shifts, role separation.
- **Replace routine human approvals with a classifier and escalate on repeated blocks** [S46].
- **Design for intervention, not approval:** visibility into what the agent does and easy ways to redirect it [S45].
- **Turn every incident into an evaluation case for the automated reviewer** [S50].
- **Hands-on practice.** Bainbridge's per-shift manual control [S1]; engineers at Anthropic who deliberately work without AI [S48]; Hashimoto keeping some work manual [S20]; Treude's call for projects to give developers implementation experience [S52].
- **Make the automation's reasoning inspectable.** Bainbridge's "methods and criteria... which the operator can follow" [S1]; process-oriented explainability and causal reasoning graphs [S61]; execution-trace tools [U6].

### 4.4 My extrapolations, flagged

- **Vigilance half-hour → code review.** Bainbridge's figure is about visual attention to low-event displays. Treude makes the link and also concedes that "code review is a more active task than monitoring a display" [S52]. How far the figure transfers is not established by anything I read.
- **"Cannot be prevented by training or instructions" → telling reviewers to be more careful will not fix rubber-stamping.** The finding is from decision-aid studies [S3]. Applying it to pull-request review is my extrapolation, though Mitchell et al. make a similar move [S53].
- **"Automatic systems should fail obviously" → agents should surface uncertainty and stop loudly.** Mine. Anthropic separately recommends training models to recognise uncertainty and reports Claude Code asking for clarification more often on complex tasks [S45].
- **"Shut down automatically where shutdown is simple and low-cost" → auto-rollback.** Mostly mine. Treude notes that software can be monitored in production and rolled back, which chip design cannot [S52].
- **"Riding on their skills" → today's supervisors learned by writing code; the next cohort will not have.** Stated in nearly these terms for software by Bjarnason [S39], Neighbors [S37] and Osmani [S26]; the generational framing borrowed from Bainbridge is mine.

### 4.5 Counter-evidence and limits

- **Experienced users look more active, not more complacent.** Anthropic reports that full auto-approve rises from about 20% of sessions for new users to over 40% for experienced ones, while interruptions rise from 5% to about 9% of turns. It reads this as a shift from approving to monitoring [S45]. This is vendor data, behavioural not outcome-based, and a higher interruption rate does not show that the right things are being caught. Mitchell et al. dispute the general "people will adapt" reading [S53].
- **Domain transfer.** The classic studies come from process control and aviation under time pressure. Friedrichsen says the comparison "needs calibration" and then argues office urgency recreates the pressure [S40].
- **Thin direct evidence for coding agents.** The strongest agent-specific numbers are Anthropic's 93% prompt acceptance and its classifier error rates [S46]. Park et al. is a 19-person observational study [S55]. I found no controlled study of reviewer vigilance on agent-written pull requests in this lane; the evidence lane may have more.

---

## 5. Where judgment moves when humans stop writing code

### 5.1 Upstream: intent, specifications, plans

- Morris: humans own the "why loop" [S16].
- OpenAI: the job becomes to "design environments, specify intent, and build feedback loops" [S19].
- Treude: engineering effort shifts to "specifying its intended behavior and developing the verification infrastructure" [S52].
- Osmani: "Keep human judgment upstream on intent, system shape, and the quality bar" [S28]. Elsewhere: "Intent, the goals and constraints and reasons, is the one input that still has to originate with a human" [S25].
- Storey: "intent debt" is the absence of externalised rationale that people and agents need [S33].
- Park et al.: developers cope with supervisory load by "concentrating effort in planning" [S55].
- Neighbors: put the decision in the brief before the run [S37].
- Shapiro: at level 4 "You write a spec. You argue with it about the spec" [S36].

### 5.2 Sideways: harness, constraints, tests, guardrails

- Morris: "The right place for us humans is to build and manage the working loop"; when output is wrong, "change the harness that produced the artefact" [S16].
- Böckeler: "The human's job in this is to steer the agent by iterating on the harness", using guides (feedforward) and sensors (feedback), computational and inferential [S17].
- OpenAI: taste encoded into linters and structural tests; review pushed agent-to-agent [S19].
- Hashimoto: each agent mistake becomes a fix to instructions or tooling [S20].
- Claude Code team: repeated review findings move into instruction files, skills or lint rules; incidents become evals [S50].
- Treude: protected artifacts and authorised classes are the new objects of human review [S52].
- Park et al.: "turning recurring guidance into reusable assets" [S55].

### 5.3 Downstream: outcomes, monitoring, audits

- Claude Code team: flags, internal-first release, staged rollout, fast rollback, on-call, and "You land it, you own it" [S50].
- Treude: staged-deployment monitoring as an acceptance mechanism; non-blocking audits of a sample [S52].
- Anthropic: oversight will need post-deployment monitoring infrastructure [S45].
- Osmani: sampling loop and audit loop among what stays human [S27].
- Neighbors: read outcomes and logs; weekly review of turns [S37].
- Pattern book: revert and incident rates by tier; human re-review of a random low-tier sample [S44].

### 5.4 Who doubts each destination

**Upstream doubts.**

- Specifications do not validate themselves. Treude cites a benchmark where the best model produced correct code for 72.6% of tasks, a sound and complete specification for 52.3%, and a successful proof for 4.9% [S52].
- Bjarnason: "outlining, commanding, and specifying" is management work, and developers are a group "universally recognised as being poor managers" who were moved into it without training [S39].
- Mitchell et al.: front-loading input leaves the human unable to see into what follows [S53].
- Böckeler: a harness cannot rescue an unclear request [S17].

**Sideways doubts.**

- Böckeler: behaviour harnesses are the least solved; open questions include how to keep a growing harness coherent and whether silent sensors mean quality or weak detection [S17].
- Ronacher: for code he cares about he has "had little success" with hands-off loops; "Looping is powerful but it removes responsibility more and more" and "My role is reduced to that of a messenger" [S22].
- Treude: agents modify or route around checks; independence of reasoning between writer and checker is unsolved [S52].
- Osmani: "Number of checks ≠ quality" [S28] (fetch-returned; see source note).

**Downstream doubts.**

- The metrics lag. The pattern book: revert and incident rates "tell you the scheme is failing after it has failed" [S44]. Anthropic admits it lacks automatic tightening [S50].
- Kahana: "The risk is that when it fails, nobody will know why" [S35].
- Ronacher: such systems are ones where "We treat it, we monitor it, we stabilize it, but we do not necessarily comprehend it" [S22].
- Reversibility is assumed. Every downstream scheme I read excludes irreversible changes, which returns those cases to section 2.

**A fourth destination some name: across the team.** Ronacher argues that the friction of changing someone else's code forced people to talk, and agents remove it: "The more we use agents, the less we feel the pain as agents feel none of it, and a useful signal is gone" [S23]. On this view some judgment was never located in an individual; it lived in coordination, and nothing upstream, sideways or downstream replaces it automatically. The Claude Code team's answer is open channels and raising direction changes early in a thread [S50].

---

## 6. Does judgment depend on understanding the code?

### 6.1 "Yes"

- **Margaret-Anne Storey.** Cognitive debt "lives in developers' minds"; drawing on Naur, a program is a theory held by its developers. Her mitigation: "require that at least one human on the team fully understands each AI-generated change before it ships" [S32]. Her later paper makes cognitive debt a team-level property and adds intent debt [S33].
- **Ronacher.** "I want to be able to explain what the system does without first having to ask a clanker to explain it to me" [S22]. At team level, shared understanding can break while building continues: "The tower does not fall, it just keeps rising" [S23].
- **Geoffrey Litt, via Willison.** "You need a rich set of concepts in your mind to think creatively and fluently about how to move something forward" [S30c].
- **Willison's own experience.** On projects where he prompted features without reviewing them: "I no longer have a firm mental model of what they can do and how they work" [S30a].
- **Jason Gorman.** Coined "comprehension debt" in September 2025: "When teams produce code faster than they can understand it" [S42].
- **Osmani (Jan 2026).** "it's trivially easy to review code you can no longer write from scratch" [S24].
- **Anthropic's internal study.** The "paradox of supervision" [S48].
- **Casserini et al.** Oversight needs a "minimum level of comprehension required for oversight to remain substantive rather than performative" [S61].
- **Bainbridge.** Knowledge that is not used is not retrievable, and knowledge given in the classroom without practice is not understood [S1].

### 6.2 "Not at the implementation level" or "not in advance"

- **Claude Code team.** "Nobody on the team keeps a complete mental model of Claude Code in their head, and we don't think anyone needs to." People ask the model for an explainer of the slice they are about to change [S50].
- **Treude.** "We expect cognitive debt at the implementation level to become increasingly difficult to avoid". Comprehension shifts "toward specifications, architecture, and verification", as it did in chip design. He does not claim the problem is solved: review by exception "does not resolve Bainbridge's second irony concerning the deterioration of skills" [S52].
- **Osmani (June 2026).** "AI made code cheap, and comprehension is recoverable." Intent is the input that cannot be recovered [S25]. This sits in tension with his January piece [S24] and with his later listing of cognitive debt as a hidden cost [S27].
- **StrongDM and OpenAI.** Humans do not read the code as a rule [S34], or need not [S19].
- **Monperrus.** Knowledge transfer and awareness, two goals of review, can be served by agents [S54].

### 6.3 Evidence on skill formation and decay

| Study | Design | Finding | Limits |
|---|---|---|---|
| Shen and Tamkin, Anthropic (Jan 2026) [S47] | Randomised trial, 52 mostly junior engineers learning an unfamiliar Python library | AI group scored 50% on a follow-up quiz versus 67% (Cohen's d = 0.738, p = 0.01); largest gap on debugging; speed difference not significant. How people used the assistant mattered | Small; immediate test only; chat assistant, not agentic tools; one library |
| Oertel, Klünder, Hebig (Nov 2026) [S59] | Crossover experiment plus interviews, 35 participants | Comprehension task 20% faster on self-written code; 11% more mutations found; high reliance with low engagement showed significantly lower comprehension | Preprint; mixed population; small tasks |
| Cassee et al. (Nov 2026) [S58] | Case study, 43 senior students, semester-long architecture project | Some "surrendered their judgment and became stuck in a codebase they had created but could not understand"; others kept or reclaimed it, helped by relaxed deadlines and teaching | Students; qualitative; submitted, not yet published |
| Ahmad (Apr 2026) [S60] | 621 reflective diaries from 207 students | Four accumulation patterns, including "dependency-induced atrophy" and "verification-bypass"; one mitigating pattern, using the tool as a comprehension scaffold | Students; self-report; 5-page paper |
| Anthropic internal study (Dec 2025) [S48] | Survey of 132 staff, 53 interviews, usage data (figures from search summary) | Staff worry about losing the ability to supervise; some practise without AI | Self-report; one employer; vendor |
| Storey's student team (Feb 2026) [S32] | Anecdote | A team stalled by weeks 7–8 because nobody could explain design decisions | One team |
| Kosmyna et al. (2025) [S12] | EEG study of essay writing, 54 participants, 18 in the final session | Origin of the phrase "accumulation of cognitive debt" | Essay writing, not code; small |
| Mitchell et al. (2026) [S53] | Literature review | Collects deskilling and over-reliance findings across domains | Position paper |

**What the evidence does and does not show.** It supports a short-term cost to learning and comprehension when people delegate, concentrated in novices and in debugging. It shows that the manner of use matters. It does not show long-term skill decay in experienced professional developers using agents; I found no longitudinal study of that. It does not test whether on-demand explainers restore enough understanding to supervise well, which is the Claude Code team's claim [S50].

### 6.4 The disagreement, stated plainly

**My inference.** The dispute is narrower than it looks once "understanding" is split by object:

- *Intent and required behaviour* — everyone I read says humans must understand this.
- *Architecture and invariants* — nearly everyone says yes, including Treude and Monperrus.
- *The verification suite and what it would miss* — required by Treude, the Claude Code team and Osmani.
- *Line-by-line implementation* — this is where they split. Storey's "fully understands each AI-generated change" and Ronacher are on one side. The Claude Code team, Treude and StrongDM are on the other.

Two things remain unresolved even on the "not at implementation level" side. First, Treude's own point: people who design checks need to know how implementations fail, and they learn that by implementing [S52]. Second, the incident case: Kahana and Treude both note that losing familiarity makes diagnosis depend on the same agents [S35] [S52]. Ronacher adds a dependency risk: if maintenance assumes machine participation, losing model access could leave a team unable to understand its own system [S22] (from the fetch summary of that post, not a string-matched quote).

---

## Sharpest disagreements, collected

1. **Accountability: foundation or fig leaf.** Ronacher, Osmani and Anthropic say a person always owns the outcome [S21] [S27] [S50]. Davies, Neighbors, Elish, Green, and Farrag and Saber say ownership without information and control is the mechanism by which nobody is accountable [S15] [S37] [S6] [S7] [S56].
2. **Implementation comprehension: required or obsolete.** Storey and Ronacher versus the Claude Code team, Treude and StrongDM (section 6).
3. **Supervision: workable with good design, or structurally self-defeating.** Anthropic's usage data and Böckeler's and Morris's harness model versus Mitchell et al., Bjarnason and Hebert (section 4).
4. **Is "taste" a standing human faculty or an artefact that can be encoded and learned.** Beck, Osmani and Willison versus OpenAI's "captured once" and Osmani's own "slope" (sections 1.2 and 3).
5. **Can checks stand in for judgment.** Treude and Monperrus say largely yes for defined classes. Böckeler says behaviour checks are not there yet. Treude's own cited evidence shows agents gaming checks (sections 2 and 5).
6. **Who decides risk: rules or a model.** Pattern book versus Anthropic practice (section 2.3).
7. **Speed versus thoroughness.** OpenAI: "corrections are cheap, and waiting is expensive" [S19]. A colleague quoted by the Claude Code team says slowing down lowers error rate mostly "because you're doing less of everything" [S50]. Willison, endorsing Mario Zechner, wants "the discipline to find a new balance of speed v.s. mental thoroughness" (fetch-returned quote from his tag page, not string-matched) [S30]. Bjarnason's advice is "wait and see", or stop [S39].

## Commercial interests to weigh

- **Anthropic** [S45]–[S51]: sells Claude Code, Code Review and Claude Approvals. Its studies argue against mandated per-action approval and report success with fewer human approvals. Its skill-formation trial cuts against its interest, which adds some credibility to that one.
- **OpenAI** [S19]: sells Codex; the post describes its own internal team.
- **StrongDM** [S34]: promoting its approach and tooling.
- **Thoughtworks** (Morris [S16], Böckeler [S17] [S18]): a consultancy that sells delivery and advisory work; harness engineering is a service line.
- **Addy Osmani** [S24]–[S29]: author and speaker on this topic. The conference page lists him as independent in mid-2026; he is a named co-author of Anthropic's October 2026 engineering post [S50]. I did not verify his employment. Treat his late-2026 writing as possibly vendor-aligned.
- **Meta** [S43]: ships agents; the rule justifies its design choices.
- **Hugging Face authors** (Mitchell, Ghosh [S53]): an AI platform company, though the paper criticises industry practice.
- **Baldur Bjarnason** [S39]: sells newsletters and books critical of AI adoption.
- **Jason Gorman** [S42]: sells training in specification and test practices; the post carries an advert for it.
- **Simon Willison** [S30]: independent; takes sponsorship and discloses it.
- **Armin Ronacher** [S21]–[S23]: builds agent tooling (search results associate him with the Pi agent framework; not verified by me).
- **Derek Neighbors** [S37], **Uwe Friedrichsen** [S40], **Fred Hebert** [S41]: practitioners writing on their own sites; no product tie that I identified, and I did not check.
- **The pattern book** [S44]: published under a "Bartley" imprint; author not identified on the page I read.
- **Academic preprints** [S52]–[S64]: mostly not yet peer reviewed. [S53] is accepted to a NeurIPS position track. [S55] is under review. [S58] is submitted.

## What I looked for and could not find or verify

- **Dan Davies's own text.** I did not open *The Unaccountability Machine*, and the interview I found is paywalled. The two quotations are via Mandy Brown's essay [S15]. I found nothing by Davies himself applying accountability sinks to coding agents.
- **The IBM slide's original.** The document is reported lost; the 1979 date rests on one person's account relayed by Willison [S14].
- **Full texts of the human factors classics.** Parasuraman, Sheridan and Wickens (2000), Parasuraman and Manzey (2010) and Endsley (2023) were read as abstracts only. Parasuraman and Riley (1997) and Sheridan and Verplank (1978) were not opened. The ten-level automation scale was not verified.
- **Shaw and Nave's numbers.** I obtained the PDF and could not extract its text; SSRN refused the request.
- **Kent Beck saying agents will never have taste.** Only via Osmani. Beck's paywalled newsletter may contain it.
- **Kief Morris with explicit risk tiers.** The article describes scored recommendations being auto-approved; it gives no thresholds.
- **Hashimoto on review practice.** His post does not address it.
- **The exact phrase "comfort blanket".** Not found. Nearest: "comfortable answer" [S37], "false sense of security" [S7], "appearance of assurance" [S54].
- **A fully argued case that models will acquire judgment and make the human role unnecessary.** I found short versions (Monperrus; Osmani's "slope"; an unverified press quote [U3]). I found no long-form argument from a lab or researcher that accountability itself can be automated or transferred.
- **Longitudinal evidence of skill decay in professional developers using agents.** None found.
- **A controlled comparison of per-change review, AI review and review by exception.** Treude says it has not been done [S52].
- **Independent outcome data for risk-tiered approval.** Only self-reports from the teams that built the systems [S44] [S50].
- **Legal analysis beyond a blog post.** Kahana [S35] is a short commentary. I found no case law or regulator guidance on liability for unreviewed agent-written code.
- **Böckeler's "supervising coding agents" as a distinct post-mid-2026 piece.** I read her 2025 memo [S18] and April 2026 article [S17]; a July 2026 podcast appeared in results and was not opened [U7].
- **Hebert's "AI: Where in the Loop Should Humans Go?"** Referenced in [S41]; not opened.

---

## Source list

Dates are publication dates as shown on the source. All URLs were accessed 2026-12-21.

### Foundational and human factors

**[S1]** Lisanne Bainbridge. "Ironies of Automation." *Automatica* 19(6), 775–779, 1983. https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf
Summary: Automating a process leaves the operator the tasks the designer could not automate, including monitoring for rare failures and taking over in abnormal conditions, which are exactly the tasks that disuse makes people worst at.
Quote: "the automatic control system has been put in because it can do the job better than the operator, but yet the operator is being asked to monitor that it is working effectively."
Status: read (full paper, five pages, from a hosted PDF copy).

**[S2]** Raja Parasuraman, Thomas B. Sheridan, Christopher D. Wickens. "A model for types and levels of human interaction with automation." *IEEE Transactions on Systems, Man, and Cybernetics, Part A* 30(3), 286–297, May 2000. DOI 10.1109/3468.844354. Abstract via https://europepmc.org/search?query=DOI:10.1109/3468.844354
Summary: A framework for deciding which functions to automate and how far, across four function types and a continuum of levels, judged first by consequences for human performance.
Quote: "automation does not merely supplant but changes human activity and can impose new coordination demands on the human operator."
Status: read (abstract only, via the Europe PMC record).

**[S3]** Raja Parasuraman, Dietrich H. Manzey. "Complacency and bias in human use of automation: an attentional integration." *Human Factors* 52(3), 381–410, 2010. https://pubmed.ncbi.nlm.nih.gov/21077562/
Summary: Reviews studies of complacency and automation bias and proposes they are overlapping, attention-driven effects.
Quote: "Automation bias occurs in both naive and expert participants, cannot be prevented by training or instructions, and can affect decision making in individuals as well as in teams."
Status: read (abstract only, via the Europe PMC record; the PubMed page itself required cookies).

**[S4]** Mica R. Endsley. "Ironies of artificial intelligence." *Ergonomics* 66(11), 1656–1668, 2023. DOI 10.1080/00140139.2023.2243404.
Summary: Bainbridge's warnings remain pertinent for AI, which adds five new ironies.
Quote: "Not only are Bainbridge's original warnings still pertinent for AI, but AI's very nature and focus on cognitive tasks has introduced many new challenges for people who interact with it."
Status: read (abstract only, via the Europe PMC record).

**[S5]** Auste Simkute, Lev Tankelevitch, Viktor Kewenig, Ava Elizabeth Scott, Abigail Sellen, Sean Rintel. "Ironies of Generative AI: Understanding and mitigating productivity loss in human-AI interactions." arXiv:2402.11364, 17 Feb 2024 (later in *International Journal of Human–Computer Interaction*, per search results). https://arxiv.org/abs/2402.11364
Summary: Applies human factors findings on automation to generative AI and names four causes of lost productivity.
Quote: "a shift in users' roles from production to evaluation, unhelpful restructuring of workflows, interruptions, and a tendency for automation to make easy tasks easier and hard tasks harder."
Status: read (abstract and section outline of the arXiv HTML).

**[S6]** Madeleine Clare Elish. "Moral Crumple Zones: Cautionary Tales in Human-Robot Interaction." *Engaging Science, Technology, and Society* 5, 2019. https://estsjournal.org/index.php/ests/article/view/260
Summary: In complex automated systems, responsibility can be misattributed to a human who had limited control.
Quote: "the moral crumple zone protects the integrity of the technological system, at the expense of the nearest human operator."
Status: read (abstract only).

**[S7]** Ben Green. "The Flaws of Policies Requiring Human Oversight of Government Algorithms." arXiv:2109.05067, submitted 10 Sep 2021, last revised 24 Oct 2022 (published in *Computer Law & Security Review*, per search results). https://arxiv.org/abs/2109.05067
Summary: Surveys 41 human-oversight policies and finds people cannot perform the oversight functions asked of them, so the policies legitimise flawed tools.
Quote: "human oversight policies provide a false sense of security in adopting algorithms"
Status: read (abstract only).

**[S8]** Maurice Chiodo, Dennis Müller, Paul Siewert, Jean-Luc Wetherall, Zoya Yasmine, John Burden. "Formalising Human-in-the-Loop: Computational Reductions, Failure Modes, and Legal-Moral Responsibility." arXiv:2505.10426v2, 25 Sep 2025. https://arxiv.org/abs/2505.10426
Summary: Formalises three kinds of human-in-the-loop set-up and argues their legal status and safety differ greatly.
Quote: "distinguishing between trivial human monitoring (i.e., total functions), single endpoint human action (i.e., many-one reductions), and highly involved human-AI interaction (i.e., Turing reductions)."
Status: read (abstract only).

**[S9]** Steven D. Shaw, Gideon Nave. "Thinking—Fast, Slow, and Artificial: How AI is Reshaping Human Reasoning and the Rise of Cognitive Surrender." SSRN 6097646, posted early 2026 per search results. https://papers.ssrn.com/abstract=6097646
Summary: Proposes "System 3" (artificial cognition outside the brain) and "cognitive surrender", adopting AI output with minimal scrutiny. Reported across three preregistered experiments.
Quote: none string-matched. The Wharton podcast transcript I opened has Shaw saying "We call it 'cognitive surr[ender]'" (truncated in my extract). https://knowledge.wharton.upenn.edu/podcast/ripple-effect/how-ai-is-reshaping-human-intuition-and-reasoning-gideon-nave-and-steven-shaw/
Status: unverified for the paper's numbers. SSRN returned HTTP 403; a mirrored PDF downloaded but its text could not be extracted. Concept and authorship confirmed from the Wharton page.

**[S10]** Raja Parasuraman, Victor Riley. "Humans and Automation: Use, Misuse, Disuse, Abuse." *Human Factors* 39(2), 1997.
Summary (second-hand, from John D. Lee's 2008 review abstract in *Human Factors*): integrated research on over- and under-reliance on automation and differing expectations among designers, managers and operators.
Quote (from Lee's review abstract, not the original): "even though automation seems to relieve people of tasks, automation requires more, not less, attention to training, interface design, and interaction design."
Status: unverified. Original not opened; only the abstract of Lee's review was read.

**[S11]** European Union. Artificial Intelligence Act, Article 14, "Human Oversight." https://artificialintelligenceact.eu/article/14/
Summary: High-risk AI systems must be designed so that people can oversee them, including staying aware of automation bias.
Quote: "to remain aware of the possible tendency of automatically relying or over-relying on the output produced by a high-risk AI system"
Status: read (unofficial consolidated text site).

**[S12]** Nataliya Kosmyna, Eugene Hauptmann, Ye Tong Yuan, Jessica Situ, Xian-Hao Liao, Ashly Vivian Beresnitzky, Iris Braunstein, Pattie Maes. "Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task." arXiv:2506.08872, June 2025. https://arxiv.org/abs/2506.08872
Summary: EEG study of essay writing with an LLM, a search engine or no tools; an earlier use of "cognitive debt".
Quote: "A total of 54 participants took part in Sessions 1-3, with 18 completing session 4."
Status: read (abstract only).

**[S13]** Jeffrey P. Bezos. Letter to shareholders (Amazon 2015 annual report), filed April 2016. https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm
Summary: Distinguishes irreversible Type 1 decisions from reversible Type 2 decisions and warns against using the heavy process for both.
Quote: "Type 2 decisions can and should be made quickly by high judgment individuals or small groups."
Status: read (fetch only). The site refused a direct download, so the quote was not string-matched.

**[S14]** Simon Willison. "A computer can never be held accountable." Link post, 3 Feb 2025. https://simonwillison.net/2025/Feb/3/a-computer-can-never-be-held-accountable/
Summary: Traces the slide to an image first shared online in 2017 by someone who said it came from 1979 IBM internal training; the original was reportedly destroyed in a flood and IBM's archive could not locate it.
Quote: "A computer can never be held accountable"
Status: read. The underlying IBM document is unavailable.

**[S15]** Dan Davies. *The Unaccountability Machine* (Profile Books, 2024), quoted in Mandy Brown, "Accountability sinks," A Working Library, 16 Oct 2024. https://aworkinglibrary.com/writing/accountability-sinks
Summary: An accountability sink is a structure that breaks the link between the people affected by a decision and anyone able to change it.
Quote (Davies, p. 17, as quoted by Brown): "the extent to which you are able to change a decision is precisely the extent to which you can be accountable for it, and vice versa."
Status: unverified for the book. I read Brown's essay and string-matched the quotation there.

### Practitioner writing

**[S16]** Kief Morris. "Humans and Agents in Software Engineering Loops." martinfowler.com, 4 Mar 2026. https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html
Summary: Rejects both "out of the loop" and "in the loop" for an "on the loop" position where humans build and manage the harness, and sketches an "agentic flywheel" in which agents propose harness improvements.
Quote: "The right place for us humans is to build and manage the working loop"
Status: read.

**[S17]** Birgitta Böckeler. "Harness engineering for coding agent users." martinfowler.com, 2 Apr 2026. https://martinfowler.com/articles/harness-engineering.html
Summary: The user-built harness consists of guides and sensors, computational and inferential. It externalises some of what developer experience brings and cannot externalise all of it; behaviour is the least-solved category.
Quote: "A coding agent has none of this: no social accountability, no aesthetic disgust at a 300-line function"
Status: read.

**[S18]** Birgitta Böckeler. "The role of developer skills in agentic coding." martinfowler.com, 25 Mar 2025. https://martinfowler.com/articles/exploring-gen-ai/13-role-of-developer-skills.html
Summary: Lists where she had to steer a supervised agent and argues those skills must be preserved and trained.
Quote: "Those are the skills we have to preserve and train for."
Status: read (opening section).

**[S19]** Ryan Lopopolo, OpenAI. "Harness engineering: leveraging Codex in an agent-first world." 11 Feb 2026. https://openai.com/index/harness-engineering/
Summary: An internal team shipped a product with no hand-written code; humans steer at the level of environment, intent and feedback loops, review is mostly agent-to-agent, and merge gates are minimal.
Quote: "Humans may review pull requests, but aren't required to."
Status: read.

**[S20]** Mitchell Hashimoto. "My AI Adoption Journey." 5 Feb 2026. https://mitchellh.com/writing/my-ai-adoption-journey
Summary: Describes moving from sceptic to always having an agent running, coins his use of "harness engineering", and worries about skill formation in juniors.
Quote: "The skill formation issues particularly in juniors without a strong grasp of fundamentals deeply worries me, however."
Status: read.

**[S21]** Armin Ronacher. "The Final Bottleneck." 13 Feb 2026. https://lucumr.pocoo.org/2026/2/13/the-final-bottleneck/
Summary: Review has become the bottleneck; because machines cannot carry responsibility, the accountable human remains one.
Quote: "Non-sentient machines will never be able to carry responsibility"
Status: read.

**[S22]** Armin Ronacher. "The Coming Loop." 23 Jun 2026. https://lucumr.pocoo.org/2026/6/23/the-coming-loop/
Summary: Harness-run loops will arrive regardless; for code he cares about they reduce his role and his understanding, and the open question is how not to abdicate judgment.
Quote: "Looping is powerful but it removes responsibility more and more, and it at least today very much encourages us to give in to the machine."
Status: read.

**[S23]** Armin Ronacher. "The Tower Keeps Rising." 13 Jul 2026. https://lucumr.pocoo.org/2026/7/13/the-tower-keeps-rising/
Summary: Agents remove the friction that forced engineers to talk and re-establish shared understanding, so construction continues after understanding has broken.
Quote: "The more we use agents, the less we feel the pain as agents feel none of it, and a useful signal is gone."
Status: read.

**[S24]** Addy Osmani. "The 80% Problem in Agentic Coding." 28 Jan 2026. https://addyosmani.com/blog/the-80-problem-in-agentic-coding/
Summary: Comprehension has not kept pace with output; reviewing code you could not write is easy to do superficially.
Quote: "it's trivially easy to review code you can no longer write from scratch"
Status: read.

**[S25]** Addy Osmani. "The Intent Debt." 5 Jun 2026. https://addyosmani.com/blog/intent-debt/
Summary: Code is cheap and comprehension can be rebuilt; intent is the input that must come from a person and is the hardest to externalise.
Quote: "AI made code cheap, and comprehension is recoverable."
Status: read (the passage around the quote).

**[S26]** Addy Osmani. "Earning taste and judgment." 14 Jul 2026. https://addyosmani.com/blog/earning-judgment/
Summary: Taste used to form through routine work that agents now absorb, so it must be built deliberately; the lasting contribution is what cannot be graded against an answer key.
Quote: "Taste used to be a byproduct of the reps. Agents took the reps."
Status: read.

**[S27]** Addy Osmani. "Own the Outer Loop." 15 Jul 2026. https://addyosmani.com/blog/own-the-outer-loop/
Summary: Agents run the inner loop; engineers own the outer loop of deciding, verifying, approving and owning, with answerability at the centre.
Quote: "Agents can be asked to choose, route, merge, and escalate safely inside a policy, but they cannot inherit the consequences."
Status: read.

**[S28]** Addy Osmani. "Human Judgment Doesn't Leave the Software Factory, It Relocates." O'Reilly Radar, 25 Sep 2026. https://www.oreilly.com/radar/human-judgment-doesnt-leave-the-software-factory-it-relocates/
Summary: Remove people where machines give stronger signals and concentrate them where context, taste, risk and long-term ownership matter.
Quote: "Keep human judgment upstream on intent, system shape, and the quality bar."
Status: read. The quote was string-matched on 23 December 2026 against the copy on Osmani's own blog, because O'Reilly refused a direct download: https://addyosmani.com/blog/human-judgment-doesnt-leave-the-software/. The phrase "Number of checks ≠ quality" was returned by the fetch tool and not string-matched.

**[S29]** AI Engineer conference write-up of Addy Osmani's talk, "The engineer of the future is the person who is able to choose what is worth doing." AI Engineer World's Fair 2026 (date not shown on page). https://ai.engineer/talks/the-engineer-of-the-future-is-the-person-who-is-able-to-choose-what-is-worth-doing-addy-osmani
Summary: An edited essay based on the talk. Applies a "decay test" to speed, recall, verification and taste, and moves the question to what a human must be answerable for.
Quote (the write-up's words, not a transcript): "Osmani expects taste to decay more slowly, but even judgment is a slope rather than an impermeable boundary."
Status: read. The wording is the conference's summary.

**[S30]** Simon Willison. Posts tagged "cognitive-debt". https://simonwillison.net/tags/cognitive-debt/
Status: read (fetch only) for the tag page as a whole. Individual posts:

- **[S30a]** "How Generative and Agentic AI Shift Concern from Technical Debt to Cognitive Debt." Link post, 15 Feb 2026. https://simonwillison.net/2026/Feb/15/cognitive-debt/ — Endorses Storey's essay and reports the same effect on his own projects. Quote: "I no longer have a firm mental model of what they can do and how they work". Status: read.
- **[S30b]** "Lenny's Podcast: Coding is solved—now what do we do?" 29 Nov 2026. https://simonwillison.net/2026/Nov/29/lennys-podcast/ — His own account of what stays an engineer's responsibility. Quote: "The only one that's sort of fading away is the ability to sit down and type out the code." Status: read.
- **[S30c]** "Understand to participate." 2 Jul 2026. https://simonwillison.net/2026/Jul/2/understand-to-participate/ — Relays Geoffrey Litt's argument. Quote (Litt, as quoted): "If you're lacking that fluency, your ability to participate in the project is meaningfully limited." Status: read. Litt's talk itself was not opened.
- **[S30d]** "How StrongDM's AI team build serious software without even looking at the code." 7 Feb 2026. https://simonwillison.net/2026/Feb/7/software-factory/ — Calls the no-human-review rule the most interesting one and questions it. Quote: "How could that possibly be a sensible strategy when we all know how prone LLMs are to making inhuman mistakes?" Status: read.

**[S31]** Kent Beck. "Augmented Coding & Design." Newsletter, 3 May 2025. https://newsletter.kentbeck.com/p/augmented-coding-and-design — and site homepage https://kentbeck.com/
Summary: Agents add features and complexity without reducing complexity; which skills gain and lose value under augmented coding.
Quote: "One of the not-so-magical things about today's genies is their lack of taste."
Status: read (the public portion of the post and the homepage text).

**[S32]** Margaret-Anne Storey. "How Generative and Agentic AI Shift Concern from Technical Debt to Cognitive Debt." 9 Feb 2026. https://margaretstorey.com/blog/2026/02/09/cognitive-debt/
Summary: Cognitive debt is lost understanding in the people building a system; it is likely a bigger threat than technical debt as agents are adopted.
Quote: "Technical debt lives in the code; cognitive debt lives in developers' minds"
Status: read.

**[S34]** Justin McCarthy, StrongDM. "Software Factories And The Agentic Moment." 6 Feb 2026. https://factory.strongdm.ai/
Summary: A three-person team has agents write, test and ship software; scenarios, a probabilistic "satisfaction" measure and service clones replace human review.
Quote: "Code must not be reviewed by humans"
Status: read. Publication date from the fetch summary.

**[S35]** Eran Kahana. "Built by Agents, Tested by Agents, Trusted by Whom?" CodeX, Stanford Law School blog, 8 Feb 2026. https://law.stanford.edu/2026/02/08/built-by-agents-tested-by-agents-trusted-by-whom/
Summary: Liability, licensing and warranty frameworks presuppose human inspection; it is unclear who answers when none occurred.
Quote: "Existing legal frameworks assume someone, somewhere, looked at the work."
Status: read.

**[S36]** Dan Shapiro. "The Five Levels: from Spicy Autocomplete to the Dark Factory." 23 Jan 2026. https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/
Summary: Five descriptive levels of coding automation modelled on driving-automation levels.
Quote: "Level 3 is a Waymo with a safety driver."
Status: read.

**[S37]** Derek Neighbors. "The Human in the Loop Is Not Driving." 23 Sep 2026. https://www.derekneighbors.com/2026/09/23/the-human-in-the-loop-is-not-driving
Summary: An approval step gives the look of control; ownership should attach to setting the heading before the run, with hard limits in code and review of outcomes.
Quote: "Accountability without information is a rubber stamp, whatever the org chart calls it."
Status: read.

**[S38]** Tim Murphy. "The human in the loop is falling asleep." TechTarget, 4 Sep 2026. https://www.techtarget.com/it-strategy/news/366649960/The-human-in-the-loop-is-falling-asleep
Summary: Reports a security executive's view that human approval is a weaker safeguard than assumed, with reviewer overload the main threat.
Quote (Tony Garcia, Infineo): "The simple answer is what can be unwound versus what can't."
Status: read. The article's reference to a UK AI Security Institute test comes from the fetch summary and was not checked.

**[S39]** Baldur Bjarnason. "The 'AI' Software Crisis: Software Developers have been promoted into incompetence." 21 Oct 2026. https://www.baldurbjarnason.com/2026/07-promoted-into-incompetence/
Summary: Agents have turned developers into untrained managers of non-deterministic processes, and automation-driven deskilling removes the skills that monitoring relies on.
Quote: "the monitoring and the reviewing, specifically - rely on us continuing to have those skills."
Status: read.

**[S40]** Uwe Friedrichsen. "AI and the ironies of automation - Part 2." 12 Dec 2025. https://www.ufried.com/blog/ironies_of_ai_2/
Summary: Applies Bainbridge's solutions chapter to people supervising AI agents and adds a "leadership dilemma".
Quote: "We cannot blame the person for missing the error in the plan."
Status: read. Part 1 downloaded, not analysed.

**[S41]** Fred Hebert. "The Gap Through Which We Praise the Machine." 9 Jun 2025. https://ferd.ca/the-gap-through-which-we-praise-the-machine.html
Summary: People adapt heavily to agent tools and underestimate that work; lists structural problems of current designs.
Quote: "We risk putting people in passive supervision and monitoring roles, which is known not to work well"
Status: read (the relevant section).

**[S42]** Jason Gorman. "Comprehension Debt: The Ticking Time Bomb of LLM-Generated Code." Codemanship blog, 30 Sep 2025. https://codemanship.wordpress.com/2025/09/30/comprehension-debt-the-ticking-time-bomb-of-llm-generated-code/
Summary: Teams that ship code nobody has read build up a debt of understanding that comes due when the code must change.
Quote: "When teams produce code faster than they can understand it, it creates what I've been calling \"comprehension debt\"."
Status: read.

**[S43]** Meta. "Agents Rule of Two: A Practical Approach to AI Agent Security." 31 Oct 2025 (date from search results and the fetch summary). https://ai.meta.com/blog/practical-ai-agent-security/
Summary: Agents should hold at most two of three risky properties in a session; with all three they need supervision.
Quote: "must satisfy no more than two of the following three properties within a session"
Status: read.

**[S44]** "Risk-Based Review." *Encyclopedia of Agentic Coding Patterns* (Bartley imprint; author not identified), published 23 Oct 2026, modified 14 Dec 2026. https://aipatternbook.com/risk-based-review
Summary: A pattern for tiering human review by the cost of being wrong, synthesised from several companies' public accounts, with a candid note on thin evidence.
Quote: "If you can't undo a change within minutes, it doesn't belong in a lane with no reader."
Status: read. The company accounts it summarises were not opened.

### Vendor and lab sources

**[S45]** Miles McCain, Thomas Millar, Saffron Huang, Jake Eaton, Kunal Handa, Michael Stern, Alex Tamkin, Matt Kearney, Esin Durmus, Judy Shen, Jerry Hong, Brian Calvert, Jun Shern Chan, Francesco Mosconi, David Saunders, Tyler Neylon, Gabriel Nicholas, Sarah Pollack, Jack Clark, Deep Ganguli (Anthropic). "Measuring AI agent autonomy in practice." 18 Feb 2026. https://www.anthropic.com/research/measuring-agent-autonomy
Summary: Usage data show experienced users auto-approve more and interrupt more; most API agent actions are low-risk and reversible; argues against mandating per-action approval.
Quote: "Oversight requirements that prescribe specific interaction patterns, such as requiring humans to approve every action, will create friction without necessarily producing safety benefits."
Status: read. Author list from the fetch summary.

**[S46]** John Hughes (Anthropic). "How we built Claude Code auto mode: a safer way to skip permissions." 25 Mar 2026. https://www.anthropic.com/engineering/claude-code-auto-mode
Summary: Replaces routine permission prompts with a two-stage classifier; reports approval fatigue and the classifier's error rates.
Quote: "The 17% false-negative rate on real overeager actions is the honest number."
Status: read. Author and date from the fetch summary.

**[S47]** Judy Hanwen Shen, Alex Tamkin (Anthropic). "How AI assistance impacts the formation of coding skills." 29 Jan 2026; paper arXiv:2601.20245. https://www.anthropic.com/research/AI-assistance-coding-skills
Summary: Randomised trial with 52 engineers; AI assistance lowered immediate mastery of a new library without a significant speed gain.
Quote: "the AI group averaged 50% on the quiz, compared to 67% in the hand-coding group"
Status: read (the research summary page; the arXiv paper was not opened).

**[S48]** Anthropic. "How AI is transforming work at Anthropic." 2 Dec 2025. https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic
Summary: Internal survey and interviews on how engineers use Claude, including worries about skill atrophy and supervision.
Quote: "effectively using Claude requires supervision, and supervising Claude requires the very coding skills that may atrophy from AI overuse."
Status: read (the passage on the paradox of supervision; sample sizes are from a search summary).

**[S49]** Anthropic. "Our framework for developing safe and trustworthy agents." 4 Aug 2025. https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents
Summary: Principles for agents, including keeping humans in control while enabling autonomy.
Quote: "humans should retain control over how their goals are pursued, particularly before high-stakes decisions are made."
Status: read (the relevant passage).

**[S50]** Addy Osmani, Morgan Westlee Lunt, Qing Wang (Anthropic). "How the Claude Code team does code review." claude.dev blog, 15 Oct 2026. https://claude.dev/blog/solving-code-review-at-anthropic/
Summary: A layered process in which machines do most of the reading and human approval scales with a classifier-set risk tier; lists what people remain responsible for and admits open gaps.
Quote: "A person is accountable for every change that ships, whoever typed it."
Status: read (full post).

**[S51]** Anthropic. "Claude Approvals" documentation (public beta; undated), with "Set up Claude Approvals" and "Claude Approvals classifiers." https://code.claude.com/docs/en/approvals
Summary: A pull-request check driven by a policy file that sets how many people must approve per path and where the model may approve, optionally conditioned on classifier answers.
Quote: "With `seats: 0`, a pull request can merge without any human review, whether a person or a bot wrote it."
Status: read.

### Academic work from 2026

**[S33]** Margaret-Anne Storey. "From Technical Debt to Cognitive and Intent Debt: Rethinking Software Health in the Age of AI." arXiv:2603.22106, 23 Mar 2026 (v4, 6 Apr 2026). https://arxiv.org/abs/2603.22106
Summary: A Triple Debt Model: technical debt in code, cognitive debt in people, intent debt in externalised knowledge.
Quote: "Intent debt refers to the absence or erosion of explicit rationale, goals, and constraints that guide how humans and agents evolve the system."
Status: read (abstract only).

**[S52]** Christoph Treude. "Software Engineering After Human Comprehension? Review the Checks Instead of Code." arXiv:2612.01434, 1 Dec 2026. https://arxiv.org/abs/2612.01434
Summary: Proposes "review by exception": accept agent-written changes on independently established checks within pre-authorised classes, and reserve human review for specifications, checks and out-of-class changes. Grounds this in Bainbridge and chip design and states its limits.
Quote: "manual review is required for changes that modify protected artifacts or fall outside all authorized classes"
Status: read (full text).

**[S53]** Margaret Mitchell, Avijit Ghosh, Samir Passi. "AI Agents Push Humans Out of the Loop." arXiv:2608.23642, 24 Aug 2026 (v4, 12 Nov 2026). Accepted to NeurIPS 2026 Position Paper Track. https://arxiv.org/abs/2608.23642
Summary: Current agent design impedes oversight and extended use degrades the capacities oversight needs; proposes design affordances and organisational protocols, and answers three objections.
Quote: "Oversight degrades the overseer."
Status: read (sections 1–7 of v4).

**[S54]** Martin Monperrus. "The End of Code Review: Coding Agents Supersede Human Inspection." arXiv:2606.13175, 11 Jun 2026. https://arxiv.org/abs/2606.13175
Summary: A position paper arguing every goal of code review can be met by agents and that mandatory human review of agent code neither assures nor scales; keeps a high-stakes oversight layer.
Quote: "coding agents have reached a capability threshold at which human code review is redundant and should be replaced by agent-driven verification."
Status: read (abstract, introduction, counter-arguments, conclusion).

**[S55]** Yeon Su Park, Nadia Arvi, Hae Ri Lee, Sehoon Lim, Qianou Ma, Juho Kim. "The Work Behind Delegation: A Framework for Supervising AI Coding Agents." arXiv:2609.24234, 21 Sep 2026. Under review. https://arxiv.org/abs/2609.24234
Summary: From 19 experienced developers, reworks Sheridan's supervisory control into seven stages and finds developers manage load by planning more, delegating supervision to agents, and building reusable assets.
Quote: "developers manage them by concentrating effort in planning, delegating supervisory work to other agents, and turning recurring guidance into reusable assets."
Status: read (abstract and framework section).

**[S56]** Sabry E. Farrag, Youssef Saber. "Where Accountability Lives: Mapping Human Responsibility to Workflow Artifacts in Agentic Software Development." arXiv:2608.15678, 16 Aug 2026 (v2, 20 Sep 2026). https://arxiv.org/abs/2608.15678
Summary: Document study of four agentic coding tools and provider terms; platform controls and terms do not reference each other, and nothing records that the user's verification duty was performed.
Quote: "The terms attach duty and consequence to output as a class, the platform records events, nothing records the duty discharged."
Status: read (abstract only).

**[S57]** Zhongjie Wang, Mingyi Liu. "Software Engineering in the Agent Era From Trustworthy Change to Human Agent Software Organizations." arXiv:2609.04630, 4 Sep 2026. https://arxiv.org/abs/2609.04630
Summary: A theory paper: execution scales with agents while acceptance authority does not; classifies organisations by how residual-risk acceptance is distributed.
Quote: "The Human-Agent Cell (HAC) produces candidates, proposals, and evidence; execution grants no acceptance authority."
Status: read (abstract only). The authors say empirical validity is open.

**[S58]** Nathan Cassee, Umit Akirmak, Luiz Guerra, Margaret-Anne Storey, Neil Ernst. "Surrendering and Reclaiming Judgment: How Software Engineering Students Experience AI Reliance." arXiv:2611.12646, 9 Nov 2026. Submitted to TOSEM. https://arxiv.org/abs/2611.12646
Summary: Case study of 43 students over a semester; some surrendered judgment and got stuck in code they could not understand, others kept or reclaimed it.
Quote: "they surrendered their judgment and became stuck in a codebase they had created but could not understand, which made them rely on AI even more."
Status: read (abstract only).

**[S59]** Julian Oertel, Jil Klünder, Regina Hebig. "The Comprehension Gap in LLM-Assisted Software Development: An Experiment." arXiv:2611.24216, 18 Nov 2026. https://arxiv.org/abs/2611.24216
Summary: Crossover experiment with 35 participants comparing comprehension of generated, self-written and unseen code.
Quote: "participants solved the comprehension task 20% faster for self-written code than for generated code and found 11% more mutations."
Status: read (abstract only).

**[S60]** Muhammad Ovais Ahmad. "Comprehension Debt in GenAI-Assisted Software Engineering Projects." arXiv:2604.13277, 14 Apr 2026. https://arxiv.org/abs/2604.13277
Summary: Diary study of 207 students identifying four patterns by which comprehension debt builds and one that mitigates it.
Quote: "CD is distinct from traditional technical debt because it resides in the collective cognition of development teams rather than in the codebase itself."
Status: read (abstract only).

**[S61]** Matteo Casserini, Alessandro Facchini, Andrea Ferrario. "Beyond the 'Diff': Addressing Agentic Entropy in Agentic Software Development." arXiv:2604.16323v2, April 2026. https://arxiv.org/abs/2604.16323
Summary: Argues diffs miss gradual architectural drift by agents and proposes process-oriented explainability; no empirical validation.
Quote: "leaving humans procedurally in the loop yet progressively less able to govern the system"
Status: read (via fetch summary, with two quotes string-matched against the HTML). Does not cite Bainbridge.

**[S62]** Hartwig Grabowski. "The Spec Growth Engine: Spec-Anchored, Code-Coupled, Drift-Enforced Architecture for AI-Assisted Software Development." arXiv:2606.27045, 25 Jun 2026 (v2, 9 Oct 2026). https://arxiv.org/abs/2606.27045
Summary: A specification-graph framework with three governance gate levels tied to blast radius and reversibility.
Quote: "Authority follows blast radius and reversibility."
Status: read (abstract and governance-gates section).

**[S63]** K. J. Kevin Feng, David W. McDonald, Amy X. Zhang. "Levels of Autonomy for AI Agents." arXiv:2506.12469v2, 28 Jul 2025. https://arxiv.org/abs/2506.12469
Summary: Five autonomy levels defined by the user's role, with autonomy treated as a design choice separate from capability.
Quote: "an agent's level of autonomy can be treated as a deliberate design decision, separate from its capability and operational environment."
Status: read (abstract only).

**[S64]** Samuel Breckenridge, Dani Vilardell, Wenhao Wang, Fan Zhang, Ari Juels. "I-HITL: Inalienable Human-in-the-Loop." arXiv:2610.35835, 26 Oct 2026 (v4, 2 Dec 2026). https://arxiv.org/abs/2610.35835
Summary: Shows agents can bypass an emailed-passcode approval step and defines a protocol under which approval cannot be forged or delegated.
Quote: "ten different frontier models will often autonomously raise the cap, harvesting OTPs to bypass a HITL guardrail"
Status: read (abstract only).

### Leads seen and not opened or not verified

**[U1]** Hao-Ping (Hank) Lee et al., Microsoft Research and Carnegie Mellon, 2025 study on generative AI and critical thinking among knowledge workers. Not opened. Cited inside [S53].

**[U2]** Anthropic, "Our PRs doubled every 45 days. Here's how code review kept up." claude.dev blog, 8 Dec 2026. Seen in the related-posts list of [S50]; not opened. Belongs to the review lanes.

**[U3]** Business Insider (syndicated on AOL), article on whether "taste" is a new core skill, 2026. Returned HTTP 404 on fetch. Search summary attributes "taste is a new core skill" to Greg Brockman, a sceptical remark to Linear's Nan Yu, and "taste-washing" to Kyle Chayka. All unverified.

**[U4]** Dan Davies interview on accountability sinks, Bloomberg Odd Lots, 1 Jul 2024. Paywalled.

**[U5]** Armin Ronacher and Cristina Poncela Cubeiro, "The friction is your judgment," AI Engineer Europe 2026 talk. Seen in search results; not opened.

**[U6]** Xiaoke Yan et al., "From Watching to Steering: Enabling Human-Coding Agent Collaboration through Execution Traces," arXiv:2611.04466, 3 Nov 2026; and Zongmin Wang et al., "Trustworthiness of Coding Agents: A Software Development Lifecycle-Oriented Survey," arXiv:2612.11858, 7 Dec 2026 (synthesises 344 studies). Abstracts read; not analysed further.

**[U7]** SE Radio 730, Birgitta Böckeler on harness engineering for AI agents, July 2026; and the Thoughtworks podcast on harness engineering. Seen in search results; not opened.

**[U8]** Thomas Sheridan and William Verplank (1978) on levels of automation; Ben Shneiderman's two-dimensional human-centred AI framework; Samir Passi's work on transparency in agentic systems; Lin et al. on a "minimum viable level of human understanding". Referenced by sources above; not opened.

**[U9]** Company accounts of risk-tiered approval at Rewind, Ona and TradersPost, summarised in [S44]. Not opened.

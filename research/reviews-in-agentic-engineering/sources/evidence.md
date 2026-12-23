# Evidence on code review and agent-written code: research notes

Lane: data, studies, incidents and rules. Opinion pieces are excluded unless they report original data. Written 2026-12-21.

**Status of this file: complete for a first pass.** All eight questions have a section. Gaps and unverified items are collected in section 9. The sections were researched in the order 1, 2, 3, 7, 4, 5, 6, 8.

## How to read these notes

- Each source entry records: who produced it, title, date, URL, the finding with its number, method and sample, one short verbatim quote, commercial interest, and a status.
- Status **read** means I opened the page and the quote comes from it. Status **unverified** means I did not, with the reason given.
- Pages were read through a fetch tool that converts the page to text and answers questions about it with a small model. Quotes marked "read" were returned by that tool as verbatim text from the page. Where I had reason to doubt a returned quote I say so.
- "Inference" marks my own reasoning. Everything else is reported from the source.
- Figures are given as the source gives them. Where I rounded, combined or re-derived a figure, I say so.

## Contents

1. What code review achieved before AI
2. The measured size of the volume problem
3. Agent-written versus human-written code
4. How well humans review AI-generated code
5. How good AI code reviewers are
6. Incidents attributed to agent-written or under-reviewed AI code
7. Compliance and regulatory rules on human review
8. Substitutes and complements with measured outcomes
9. What I looked for and could not find or verify
10. Source list

---

## 1. What code review achieved before AI

### Summary of what the evidence supports

- **Most review comments are not about defects.** Four independent data sets agree on the rough proportion. Microsoft (2013): 14% of 570 classified comments concerned defects, 29% code improvement. Microsoft (2015 talk): about 15% of comments indicate a possible defect, at least 50% concern maintainability. Mäntylä and Lassenius (2009): 75% of review findings were evolvability issues, not functional ones. Beller et al. (2014, not read in full): the same 75:25 split in two open-source projects.
- **Practitioners still say they review to find defects.** At Microsoft, finding defects was the top-ranked motivation. At Google the stated purposes are education, maintaining norms, gatekeeping and accident prevention, and review was introduced there for readability and maintainability.
- **Review coverage and participation correlate with fewer post-release defects** (McIntosh et al., Qt, VTK, ITK). This is correlational.
- **Reviewed code still ships bugs at a high rate.** In Mozilla, 54% of reviewed changes were later implicated in a bug.
- **Human reviewers have measurable limits.** Usefulness of comments falls as the number of files rises (noticeable from about 20 files at Microsoft). Larger, more complex changes are associated with lower defect detection in a controlled experiment. Security defects are missed often: in one experiment no reviewer out of 30 found all seven planted vulnerabilities and about 20% found none.
- **The "200 to 400 lines, under 500 lines an hour, 60 minutes" rule is weakly sourced.** It comes from a vendor's study of one team using the vendor's tool. The independent figure closest to it (200 lines an hour) comes from students reviewing their own code.

### 1.1 What share of comments concern defects

**Bacchelli and Bird, "Expectations, Outcomes, and Challenges of Modern Code Review", ICSE 2013.** Status: read (PDF text extracted locally).
- URL: https://sback.it/publications/icse2013.pdf
- Method: observed and interviewed 17 developers across 16 Microsoft product teams; manually classified 570 comments from 200 review threads in CodeFlow; surveyed 165 managers and 873 programmers (44% response rate for programmers).
- Finding: code improvement was the most frequent comment category, 165 of 570 (29%). Defects were fourth of nine categories, 78 of 570 (14%). Of the 78 defect comments, 65 were on logical issues, 6 high-level, 5 security, 3 exception handling.
- Quote: "the category defect is the only the fourth most frequent, out of nine items, with 78 (14%) comments."
- Quote on what this means: "review does not result in identifying defects as often as project members would like and even more rarely detects deep, subtle, or “macro” level issues."
- Motivation survey: finding defects ranked first among programmers. Code improvement was the primary motivation for 337 (39%) programmers.
- Second finding: understanding is the central difficulty. Quote: "code and change understanding is the key aspect of code reviewing".
- Commercial interest: none in the finding. Authors were at Microsoft Research and the University of Lugano.
- Caveat stated by the authors: 570 comments may be too small a sample to represent the population.

**Czerwonka, Greiler and Tilford, "Code Reviews Do Not Find Bugs: How the Current Code Review Best Practice Slows Us Down", ICSE 2015 (SEIP track).** Status: read (PDF text extracted locally).
- URL: https://www.microsoft.com/en-us/research/wp-content/uploads/2015/05/PID3556473.pdf
- What it is: a two-page talk abstract by Microsoft engineers. It reports figures from Microsoft's internal data and related Microsoft studies. It does not describe a method or sample for the 15% figure. Treat it as an experience report, not a study.
- Quote: "Only about 15% of comments provided by reviewers indicate a possible defect, much less a blocking defect."
- Quote: "feedback related to the long-term code maintainability that comprises a much larger portion of comments provided by reviewers; at least 50% of all."
- Reviewer familiarity: without prior exposure to the code, "on average only 33% of any reviewer’s comments are deemed useful by the author of a change", rising to about 67% by the third review of the same area.
- Size: usefulness falls with files in the review; "The decrease however only starts to be noticeable for reviews with 20 or more changed files."
- Cost: "Developers spend on average six hours a week reviewing changes of others" (cited to Bosu and Carver 2013). Median time to all sign-offs "is about 24 hours" (cited to Rigby and Bird 2013).
- Commercial interest: none. The authors ran Microsoft's internal engineering tools team.

**Mäntylä and Lassenius, "What Types of Defects Are Really Discovered in Code Reviews?", IEEE Transactions on Software Engineering 35(3), 2009.** Status: abstract read on the first author's page; full paper not read (the PDF link returned an HTML page).
- URL: https://mmantyla.github.io/wiki/What+Types+of+Defects+Are+Really+Discovered+in+Code+Reviews%253F.html
- Method: classified defects from nine industrial C/C++ reviews (388 defects) and 23 student Java reviews (371 defects).
- Quote: "75 percent of defects found during the review do not affect the visible functionality of the software."
- Commercial interest: none (academic).

**Beller, Bacchelli, Zaidman and Juergens, "Modern Code Reviews in Open-Source Projects: Which Problems Do They Fix?", MSR 2014.** Status: unverified. The TU Delft repository timed out twice and another mirror returned 404. The figures below come from a search-result summary of the abstract.
- URL: https://repository.tudelft.nl/record/uuid:8747d363-137b-4a9a-a02a-f8aebd26c674
- Reported finding: over 1,400 review-triggered changes in two open-source projects (ConQAT, GROMACS) classified; 75:25 ratio of maintainability to functional changes; 7% to 35% of review comments were discarded; 10% to 22% of changes were not triggered by an explicit review comment.

**Bosu, Greiler and Bird, "Characteristics of Useful Code Reviews: An Empirical Study at Microsoft", MSR 2015.** Status: read (PDF text extracted locally).
- URL: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/bosu2015useful.pdf
- Method: interviews with developers who rated comments, then a classifier applied to about 1.5 million comments from 190,050 review requests in five Microsoft projects.
- Finding: comment "usefulness density" was 63.3% to 68.6% across Azure, Bing, Visual Studio, Exchange (the four projects whose rows I read). Roughly a third of comments were not useful to the author.
- Quote: "the more files that are in a change, the lower the proportion of comments in the code review that will be of value to the author of the change."
- Quote: "most of the review comments are unrelated to any types of functional defects."
- Commercial interest: none.

### 1.2 What review is for, according to the studies

**Sadowski, Söderberg, Church, Sipko and Bacchelli, "Modern Code Review: A Case Study at Google", ICSE-SEIP 2018.** Status: read (PDF text extracted locally).
- URL: https://sback.it/publications/icse2018seip.pdf
- Method: 12 interviews, a survey with 44 responses (45% response rate), and review-tool logs for 9 million reviewed changes over two years.
- Purpose: four themes for what developers expect: "education, maintaining norms, gatekeeping, and accident prevention."
- Quote: "Reviewing was introduced at Google to ensure code readability and maintainability."
- An interviewee is reported as saying that although it is great if reviewers find bugs, the foremost reason for introducing review was understandability and maintainability.
- Size and speed: median lines modified is 24. Over 35% of changes modify one file; about 90% modify fewer than 10 files. "The overall (all code sizes) median latency for the entire review process is under 4 hours." Median developer authors about 3 changes a week and reviews 4. Developers spend an average of 3.2 hours a week reviewing (median 2.6).
- Reviewers: one reviewer is often deemed sufficient, against two in the other projects studied.
- Comments per change grow with size, peaking at 12.5 comments for changes of about 1,250 lines.
- Commercial interest: none in the finding. Four authors were Google employees describing their employer's process.
- Relevance: Google's fast review depends on very small changes and one required reviewer. Inference: a 24-line median is far below the size of typical agent-authored pull requests reported in section 2, so Google's latency figures do not transfer.

**Rigby and Bird, "Convergent Contemporary Software Peer Review Practices", ESEC/FSE 2013.** Status: read (PDF text extracted locally; some text garbled by extraction).
- URL: https://users.encs.concordia.ca/~pcr/paper/Rigby2013FSE.pdf
- Method: review data from Android, Chromium OS, Bing, Office, MS SQL and AMD projects, compared with earlier open-source data.
- Five "convergent practices": lightweight flexible process; reviews happen early, quickly and frequently; change sizes are small; two reviewers find an optimal number of defects; review "has changed from a defect finding activity to a group problem solving activity".
- Median time to approval, as quoted in Sadowski et al.: 17.5 hours AMD, 15.7 hours Chrome OS, and 14.7, 19.8 and 18.9 hours for the three Microsoft projects. Median change size 44 lines at AMD, 263 at Lucent.
- Commercial interest: none.

**McIntosh, Kamei, Adams and Hassan, "The Impact of Code Review Coverage and Code Review Participation on Software Quality", MSR 2014.** Status: read (PDF text extracted locally).
- URL: https://rebels.cs.uwaterloo.ca/papers/msr2014_mcintosh.pdf
- Method: regression models on Qt, VTK and ITK components, linking review coverage and participation to post-release defects.
- Quote: "Low code review coverage and participation are estimated to produce components with up to two and five additional post-release defects respectively."
- Limit: observational. It shows association after controlling for size and complexity, not that review caused the difference.
- Commercial interest: none.

### 1.3 Limits of human reviewers

**Kononenko, Baysal, Guerrouj, Cao and Godfrey, "Investigating Code Review Quality: Do People and Participation Matter?", ICSME 2015.** Status: read (PDF text extracted locally).
- URL: https://plg.uwaterloo.ca/~migod/papers/2015/icsme15-OleksiiOlgaLatifa.pdf
- Method: Mozilla commits linked to review records; bug-inducing changes identified by the SZZ algorithm (a heuristic with known false positives).
- Quote: "overall 54% of Mozilla code reviews missed bugs in the approved commits." Per module: Core 54.3%, Firefox 54.2%, Firefox for Android 56%.
- Size effect, quote: "All models suggest that the larger the code changes, the easier it is for reviewers to miss bugs."
- Reviewer workload and experience were also associated with review quality.
- Commercial interest: none.

**Baum, Schneider and Bacchelli, "Associating Working Memory Capacity and Code Change Ordering with Code Review Performance", Empirical Software Engineering 24(4), 2019.** Status: read (preprint PDF text extracted locally).
- URL: https://tobiasbaum.github.io/rp/memoryCodeOrderAndReview.pdf
- Method: controlled experiment, 50 participants, mostly professional developers, reviewing one small and two larger changes with seeded defects.
- Quote: "We get confirmatory evidence that larger, more complex changes are associated with lower defect detection effectiveness".
- Working memory capacity was moderately associated with finding delocalized defects (defects that need information from several places) and only very weakly with other types.
- Commercial interest: none.
- I did not extract per-condition detection percentages.

**Edmundson et al., "An Empirical Study on the Effectiveness of Security Code Review", ESSoS 2013.** Status: read (PDF text extracted locally).
- URL: https://people.eecs.berkeley.edu/~daw/papers/coderev-essos13.pdf
- Method: 30 hired developers each reviewed a small web application with seven known vulnerabilities (XSS, CSRF, SQL injection).
- Quote: "none of the subjects found all confirmed vulnerabilities".
- "The average number of correct vulnerabilities found was 2.33 with a standard deviation of 1.67." None found more than five of seven; about 20% found none. More experience did not predict better results.
- Simulation from their data: 10 reviewers have about an 80% chance of finding all vulnerabilities between them.
- Commercial interest: none.

**Braz, Aeberhard, Çalikli and Bacchelli, "Less is More: Supporting Developers in Vulnerability Detection during Code Review", ICSE 2022.** Status: read (arXiv PDF text extracted locally).
- URL: https://arxiv.org/abs/2202.04586
- Method: online experiment, 150 valid participants, 71% with three or more years of professional experience.
- Quote: "simply asking reviewers to focus on security during the code review increases eight times the probability of vulnerability detection."
- A security checklist added no significant further improvement. Overall, 37% and 53% of participants found the two planted vulnerabilities.
- Relevance: what reviewers are told to look for changes what they find. Inference: an unprompted human review is a poor security control.
- Commercial interest: none.

**Kemerer and Paulk, "The Impact of Design and Code Reviews on Software Quality: An Empirical Study Based on PSP Data", IEEE Transactions on Software Engineering 35(4), 2009.** Status: read (PDF text extracted locally).
- URL: https://sites.pitt.edu/~ckemerer/PSP_Data.pdf
- Method: regression and mixed models on two data sets of 371 and 246 programs written under the Personal Software Process.
- Quote: "The recommended review rate of 200 LOC/hour or less was found to be an effective rate for individual reviews, identifying nearly two-thirds of the defects in design reviews and more than half of the defects in code reviews."
- Limit: the data come from PSP classes, where each developer reviews their own course assignment. This is not peer review of someone else's change, and the programs are small exercises. The authors present the result as a "floor" for inspection performance in a team setting.
- Commercial interest: none (academic), though PSP was a Software Engineering Institute training product.

**SmartBear, "Best Practices for Peer Code Review" (web page, undated), reporting the SmartBear study at Cisco.** Status: page read. The underlying study (Jason Cohen, "Best Kept Secrets of Peer Code Review", 2006, chapter 5) was not read.
- URL: https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/
- Claims on the page: "developers should review no more than 200 to 400 lines of code (LOC) at a time"; "a review of 200-400 LOC over 60 to 90 minutes should yield 70-90% defect discovery"; "SmartBear research shows a significant drop in defect density at rates faster than 500 LOC per hour"; "performance starts dropping off after about 60 minutes."
- Study details: the page says only "A SmartBear study of a Cisco Systems programming team." Search summaries of SmartBear-affiliated articles give 2,500 reviews, 3.2 million lines, 50 developers, 10 months. I could not open a page that states those figures (one redirected, one did not resolve), so they are unverified.
- Commercial interest: yes. SmartBear sells Collaborator, the review tool used in the study, and the page promotes it. The study was run by the vendor's founder.
- Weakness: the outcome measure is defects logged per line during review, with no independent count of defects present. "Defect density falls in big, fast reviews" is therefore compatible with reviewers finding less, and it cannot give a detection rate. The 70-90% figure has no stated derivation on the page.

### 1.4 Conflicts and cautions

- The 14% (Bacchelli and Bird), 15% (Czerwonka et al.) and 25% (Mäntylä and Lassenius; Beller et al.) figures count different things. The first two are shares of comments. The second two are shares of defects or changes found by review. They agree in direction, not in definition.
- "Review finds few bugs" does not mean "review prevents few bugs". None of these studies measures defects that authors avoided because they knew a review was coming. I found no study that measures that deterrent effect.
- All of this research concerns human-written changes, mostly small ones, reviewed by colleagues who know the code base.

## 2. The measured size of the volume problem

### Summary of what the evidence supports

- **Volume has risen sharply and agents now start a large share of pull requests.** GitHub reports 1.3 billion merged pull requests in its 2026 year and says more than 40% of pull requests started with a detectable agent draft by September 2026, up from 17% in March. This is platform telemetry from a company that sells a coding agent. No independent source can see the same data.
- **Review time and pull-request size rise with AI adoption in vendor telemetry.** Faros AI and LinearB both report this. Both sell engineering analytics. Both are correlational.
- **The only independent figures are academic studies of public GitHub repositories**, and they describe open source in 2025, not companies in late 2026.
- **I found no independent, organisation-level measurement of review queue length.** Every queue or wait-time figure comes from a vendor.
- **A widely repeated claim is a misreading.** "31% of pull requests merge with no review" is not what Faros reported. Faros reported a 31.3% *rise* in pull requests merged with no review between low-adoption and high-adoption periods. The base rate is not given on the pages I read.

### 2.1 Platform-wide counts

**GitHub, "Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents", 28 October 2026 (edited 6 November 2026).** Status: read.
- URL as fetched: https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/
- Method: GitHub's own telemetry, public and private repositories, for 1 October 2025 to 30 September 2026.
- Quote: "Merged pull requests more than tripled to 1.3 billion over the same period, an average of 3.5 million a day." The chart gives 538 million for 2025 and 402 million for 2024, so "tripled" is against 2024. Against 2025 it is about 2.4 times (my arithmetic).
- Quote: "more than 40% of pull requests on GitHub started with an agent's first draft", "up from 17% in March." "That is 110 million in September alone, about 6x March's volume."
- Definition: "A pull request whose first draft came from a coding agent that we can detect." GitHub calls this "a floor, since not all agent use may be detected."
- Merge rate within two weeks: "83% of agent-involved pull requests merged within two weeks" in February against about 86% without detected agent involvement. "By September, agent pull requests were at 90%, while the comparison group held at about 86%."
- Size proxy: about 87% of agent pull requests changed multiple files, against 79% without detected agent involvement.
- Pushes: 17.9 billion in 12 months (6.7 billion in 2025). Commits: 34.3 billion (12.9 billion in 2025).
- Not reported: review time, time to merge, comments per pull request, pull requests merged without review.
- Commercial interest: yes. GitHub sells Copilot, its coding agent and Copilot code review. A high merge rate for agent pull requests supports that product.
- Caution: a pull request "started with an agent's first draft" includes work a human directed and then edited. A merged pull request on GitHub includes personal and single-author repositories where nobody reviews anything. The 90% merge rate therefore says little about review in teams.

### 2.2 Vendor telemetry on review time, size and unreviewed merges

**Faros AI, "The AI Productivity Paradox Report 2025", 23 July 2025.** Status: summary page read; full report not read.
- URL: https://www.faros.ai/blog/ai-productivity-paradox-report-2025
- Sample: over 10,000 developers, 1,255 teams, multiple companies, up to two years of history.
- Method: telemetry from task trackers, version control, CI/CD and incident systems. For each team, the percent change between its two lowest-AI-adoption quarters and its two highest. Spearman correlation, reported only where at least six companies had data and p < 0.05.
- Findings at team level: tasks completed +21%, pull requests merged +98%, pull-request review time +91%, average pull-request size +154%, bugs per developer +9%.
- Quote: "PR review time increases 91%."
- Quote: "we observed no significant correlation between AI adoption and improvements at the company level."
- Commercial interest: yes. Faros sells engineering-analytics software that measures exactly these metrics.
- Limits: correlational. The comparison is between time periods within a team, so anything else that changed over those quarters is mixed in.

**Faros AI, "Ten takeaways from the AI Engineering Report 2026: The Acceleration Whiplash", April 2026 (page metadata gives 12 April 2026).** Status: summary page read; full PDF not read.
- URL: https://faros.ai/blog/ai-acceleration-whiplash-takeaways
- Sample: 22,000 developers, more than 4,000 teams, two years of telemetry.
- Method, quote: "metric change between periods of lowest and highest AI adoption within each organization."
- Findings: median time in review +441.5%; median time to first review +156.6%; average time in review +199.6%; pull requests merged with no review +31.3%; bugs per developer +54%; incidents-to-pull-request ratio +242.7%; monthly incidents +57.9%; code churn (lines deleted to lines added) +861%; task throughput per developer +33.7%.
- Faros on the no-review figure: "We do not believe this reflects a deliberate decision to bypass oversight."
- Faros on the incident ratio: "a single PR can be linked to multiple incidents, and not every incident traces directly to the most recent merge."
- Commercial interest: yes, as above.
- Limits: same design. The 2025 and 2026 figures come from different cohorts, so +91% and +441.5% are not two points on one trend line. Percent changes on medians can be large when the base is small; the base values are not on the page.

**Faros AI, "The Speed Trap: 8 takeaways from our latest AI engineering research", 18 September 2026.** Status: summary page read; full report gated and not read.
- URL: https://www.faros.ai/blog/ai-speed-trap-takeaways
- Sample: 22,000 developers, 4,000 teams, most recent 12 months. This edition compares deeper adoption among already-high adopters.
- Findings: pull requests merged without review +76.3% ("That figure has increased to 76.3%"); average pull-request size +71.8%; time in QA +300.6%; incidents per pull request +14.5% (down from +242.7%); monthly incidents +125.4%. Agents open "13–14% of PRs at the leading edge." "Many companies running AI review on 50–80% of PRs".
- Limits: the page gives no method. Faros calls its agentic-review findings "correlational".
- Commercial interest: yes.

**LinearB, "2026 Software Engineering Benchmarks Report" (PDF dated December 2025 by its upload path).** Status: read (PDF text extracted locally).
- URL: https://assets.linearb.io/image/upload/v1765300694/resources/LinearB_2026_Software_Engineering_Benchmarks_Report.pdf
- Sample: 8,109,244 pull requests, 4,813 teams, 163,820 active contributors, 42 countries. All LinearB customers. Aggregation uses the 75th percentile.
- Definitions: "Agentic AI PRs" are pull requests created by agents such as Devin, Copilot Coding Agent and OpenAI Codex. "AI-Assisted" and "Unassisted" are the other two classes. I did not find how the report detects assistance.
- Acceptance: "With manual PRs merging at 84.4% and AI PRs merging at just 32.7%". Acceptance means merged within 30 days.
- Wait: "At the P75 mark, Agentic AI PRs sit idle for 1,055 minutes before a reviewer even opens them, compared to just 201 minutes for Unassisted PRs." AI-assisted: 496 minutes. The report's headline says 5.3 times.
- Size: "AI-Assisted PRs are 2.6x larger than Unassisted ones."
- The report's own explanation of low acceptance: agent pull requests often have no human owner pushing them to merge and are used for low-priority backlog work. So the 32.7% figure measures neglect as well as quality.
- Commercial interest: yes. LinearB sells engineering analytics and AI workflow tooling.
- Conflict with GitHub: LinearB reports 32.7% of AI pull requests merged within 30 days (data to late 2025, company repositories). GitHub reports 90% of agent pull requests merged within two weeks (September 2026, all repositories). The populations, dates and definitions differ, so both can be true. Neither supports a general statement about agent pull-request quality.

### 2.3 Survey evidence

**DORA (Google Cloud), "State of AI-assisted Software Development 2025".** Status: read (PDF text extracted locally; 142 pages, searched not read end to end).
- URL: https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf
- Method: survey of "nearly 5,000 technology professionals" plus more than 100 hours of qualitative data. Self-reported. Effects are model estimates with credible intervals.
- Quote: "AI adoption now improves software delivery throughput, a key shift from last year. However, it still increases delivery instability."
- Quote: "a notable portion (30%) currently report little to no trust in the code generated by AI".
- On size: the report hypothesises that instability rises "in part, because it is harder to review larger batches of code." That is the authors' hypothesis, not a measured result.
- Commercial interest: Google sells AI coding tools. DORA's research programme predates them and publishes unfavourable findings, as here.

**DORA (Google Cloud), "ROI of AI-assisted Software Development" (2026).** Status: unverified. The report is behind a form. I read InfoQ's summary of 11 May 2026 (https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/) and the DORA landing page, which is dated 22 April 2026 and has no findings on it.
- As reported by InfoQ: it is a value model built on the 2025 survey, not new data. It names a "verification tax" as one of three causes of an early productivity dip. InfoQ quotes: "More code moving faster can overwhelm existing deployment pipelines and manual review gates." The example calculator assumes change failure rate rising from 5% to 6%.
- A search summary attributed "441% longer review" and "31% of PRs merge with no human review" to DORA. Those are Faros figures. I found no such numbers in DORA material.

### 2.4 One company's own figures

**Anthropic, "How the Claude Code team does code review", 15 October 2026 (Osmani, Lunt, Wang).** Status: read.
- URL: https://claude.dev/blog/solving-code-review-at-anthropic/
- Quote: "changes landing per day went from about 2,500 in May to more than 30,000 in September." This is the company's monorepo.
- Quote: "From June to September, merged pull requests to Claude Code's codebase more than doubled while the share that had to be reverted fell by more than 40 percent."
- Quote: "Claude writes about 90 percent of Claude Code's own code."
- Commercial interest: yes. Anthropic sells Claude Code and a code review product; the post describes its own practice with its own product.
- Limits: no absolute revert rate, no incident counts, no definition of "had to be reverted", no method. A falling revert share alongside doubling volume is also what you would see if the added pull requests were mostly small low-risk ones. That is my inference; the post does not break volume down by risk tier.

### 2.5 Independent academic counts (public GitHub)

**Li, Zhang and Hassan, "The Rise of AI Teammates in Software Engineering (SE) 3.0: How Autonomous Coding Agents Are Reshaping Software Engineering" (the AIDev dataset), arXiv 2507.15003, 20 July 2025.** Status: read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2507.15003
- Sample: 456,535 agentic pull requests from OpenAI Codex, GitHub Copilot, Devin, Cursor and Claude Code, found by bot names, branch prefixes and co-author messages. A "popular" subset keeps repositories with at least 500 stars: 7,122 pull requests, 856 repositories.
- Acceptance: "OpenAI Codex achieves the highest acceptance rate at 64%, followed by Devin at 49% and GitHub Copilot at 35%", "ranging from 15 to 40 percentage points below human performance". Documentation pull requests are the exception: Codex 88.6% and Claude Code 85.7% against a human baseline of 76.5%.
- Speed: accepted Codex pull requests "close in a median of 0.3 hours (18 minutes), which is significantly faster than Human-PRs (3.9 hours)". The authors say this raises questions about review depth.
- Unreviewed: in the popular subset, "both Human-PRs and Agentic-PRs receive no explicit review in the majority of cases (75.3% and 58.2%, respectively)". Bot reviewers appear on 20.1% of agentic pull requests against 10.0% of human ones.
- Closed loops: "Autonomous Coding Agents and their paired review bots often originate from the same provider".
- Scale anecdote: one developer produced 164 agentic pull requests in 3 days against 176 human ones over 3 years.
- Commercial interest: none (Queen's University).
- Limits: public repositories, data to mid-2025, detection by visible signatures only. An expanded version (arXiv 2602.09185, February 2026) reports 932,791 agentic pull requests across 116,211 repositories with a cut-off of 1 August 2025; I downloaded it but took no figures from it beyond the search summary.

**Raida and Hou, "Early Adoption of Agentic Coding Tools by GitHub Projects", arXiv 2607.14037, July 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2607.14037
- Sample: 25,264 agentic pull requests from 2,361 popular GitHub repositories.
- Quote: "the median repository generates only one to two agentic PRs during a three-month period".
- Quote: "human-agent collaboration is dominated by a single-human oversight model".
- Commercial interest: none.
- Relevance: in popular open-source projects the flood is concentrated in a minority of repositories. This conflicts in tone with GitHub's platform-wide 40% figure, which includes private and personal repositories. Both can be true.

### 2.6 The one independent study inside a company

**He, Agarwal, Denisov-Blanch, Azaletskiy, Koyejo and Vasilescu, "AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise '2×' Mandate", arXiv 2607.01904, July 2026.** Status: read (PDF text extracted locally; searched, not read end to end).
- URL: https://arxiv.org/abs/2607.01904
- Setting: one mid-sized software company whose CTO set a goal in June 2025 of doubling merged pull requests per engineer.
- Sample: 802 developers, 196,212 pull requests, January 2024 to April 2026, plus Cursor and Claude Code usage logs. Design: staggered difference-in-differences comparing each developer before and after they started using AI tools.
- Throughput: the target was reached in the tenth month. Throughput rose about 12% when each developer started using AI and kept rising with accumulated use.
- Review load, quote: "PR volume grew 3.1× over the early-2025 baseline", "while the pool of developers acting as reviewers grew only 1.5×, so the load per reviewer roughly doubled (2.0×)."
- Human review coverage, quote: "The share of PRs receiving at least one human review fell from 89% to 68%, while the share receiving an automated AI review increased from ∼19% to ∼84%".
- Thinning, quote: "The substantive share fell from ∼39% to ∼21% of PRs while silent approvals stayed at ∼50%". The median reviewer's commented reviews stayed flat at about 3 a month while their silent approvals roughly doubled.
- Per pull request: AI-authored pull requests got about 9% more human comments and took about 20% longer from first human review to merge.
- Outcome proxies, quote: "Revert rates and post-merge fixes stayed flat".
- Commercial interest: none declared in the parts I read. Authors are at Carnegie Mellon and Stanford; one author's affiliation was not visible in the extract.
- Limits stated by the authors: adoption was not randomized; throughput is only a proxy for productivity. One company. Revert rate and post-merge fixes are coarse measures of quality.
- Why it matters: this is the only source I found that measures review load, human review coverage, review depth and a quality proxy together, inside one organisation, with a stated method, from authors who sell nothing.

### 2.7 What is independent and what is not

| Figure | Source | Independent? |
|---|---|---|
| 1.3 billion merged pull requests; 40% agent-started | GitHub | No. Platform owner and agent vendor. Only possible source. |
| Review time +91% (2025), +441.5% (2026) | Faros AI | No. Analytics vendor, customers only, correlational. |
| Unreviewed merges +31.3%, then +76.3% | Faros AI | No. Relative change, base rate not given. |
| Agent pull requests wait 5.3 times longer; 32.7% merged | LinearB | No. Analytics vendor, customers only. |
| Throughput up, instability up | DORA | Partly. Google-funded, self-reported survey, long-running research programme. |
| Agent acceptance 35% to 64%; 58.2% unreviewed | AIDev (Queen's) | Yes. Public repositories only, mid-2025. |
| 2,500 to 30,000 changes a day | Anthropic | No. One company describing itself. |
| Reviewer load doubled; human review coverage 89% to 68% | He et al., arXiv 2607.01904 | Yes. Academic authors, one unnamed company. |

## 3. Agent-written versus human-written code

### Summary of what the evidence supports

- **Passing tests is not the same as being mergeable.** METR had maintainers blind-review 296 agent pull requests that passed SWE-bench Verified's tests. The automated grader scored about 24 percentage points above the maintainers' merge decisions. This is the strongest single piece of evidence on the question, and it is independent.
- **Projects that adopt agents accumulate static-analysis warnings and complexity.** Two quasi-experimental studies from Carnegie Mellon find persistent increases (warnings +30% and complexity +41% after Cursor adoption; +18% and +39% after first agent pull request). Open source only.
- **Agent pull requests were accepted less often than human ones on public GitHub in 2025**, except for documentation. GitHub's own 2026 data shows the gap closed and reversed. The two are not comparable (section 2.2).
- **Security: models still produce vulnerable code on security-sensitive prompts at a rate that has not improved** according to a security vendor's benchmark (about 44% of tasks). Independent work on agent pull requests finds security smells in 38.9% and a net-negative effect of agents' dependency choices.
- **Defect rates in production: evidence conflicts.** Vendor telemetry reports more bugs and incidents with AI adoption. The one independent enterprise study found flat revert and post-merge-fix rates. One company reports falling reverts.
- **The widely quoted "AI code has 1.7 times more issues" figure is weak.** It comes from an AI-review vendor, on 470 pull requests, with authorship guessed from signals, and the page does not say that a human validated the issues.

### 3.1 Would a maintainer merge it?

**Whitfill, Wu, Becker and Rush (METR), "Many SWE-bench-Passing PRs Would Not Be Merged into Main", 10 March 2026.** Status: read.
- URL: https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/
- Method: "4 active maintainers from 3 SWE-bench Verified repositories review 296 AI-generated pull requests." Two from scikit-learn, one from Sphinx, one from pytest, covering 95 of 500 issues. Agents: Claude 3.5 Sonnet, 3.7 Sonnet, 4 Opus, 4.5 Sonnet and GPT-5. Blinded: "The maintainers are not told the source of the pull request." Human-written original patches were mixed in as a baseline.
- Finding: "roughly half of test-passing SWE-bench Verified PRs" would not be merged, after adjusting for noise in maintainer decisions.
- Size of gap: "the automated grader is on average about 24.2 percentage points (standard error: 2.7) higher" than maintainer merge decisions.
- Human baseline: maintainers would merge about 68% of the original human patches. Results are normalised to that baseline.
- Trend: maintainer merge rates improve about 9.6 points a year more slowly than grader scores, which the authors call "only weak evidence".
- Rejection categories: code quality, breaks other code, core functionality failure, other. No percentages in the text.
- Caveats stated: "We are not claiming that agents have a capability limitation that prevents them from passing maintainer review." Agents had one attempt; humans normally iterate on feedback. No CI was available to reviewers. The newest model studied is Claude Sonnet 4.5.
- Commercial interest: none. METR is a non-profit evaluator.
- Relevance: a pull request that passes its tests has roughly even odds of failing a maintainer's bar, for models up to late 2025. Whether that still holds for late-2026 models is not measured.

**Kattakinda, Wang and Feizi (RELAI.ai), "MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing", arXiv 2612.02506, December 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2612.02506
- Method: 50 tasks from recent pull requests in 20 open-source repositories. Six agent configurations, three runs each, 900 attempts. "Merge-ready" means tests pass, the repository's own code checks pass, and a code-review judge has no requests.
- Finding: "of 900 attempts, 400 are solved but only 172 are merge-ready". Merge-ready rates "stay between 11% and 26%" across agents and range from 3% to 40% across repositories.
- Reproducibility: the top agent is merge-ready at least once on 20 tasks but in all three runs on only 6.
- Limits: the merge-ready judgment comes from an automated review judge, not from maintainers. Fifty tasks.
- Commercial interest: likely. The authors are at RELAI.ai, a company, and the paper promotes its plugin. Not independent in the way METR is.

**Acceptance and merge rates** are in section 2: AIDev (Codex 64%, Devin 49%, Copilot 35% in 2025, 15 to 40 points below humans); LinearB (32.7% against 84.4%); GitHub (90% against about 86% in September 2026).

### 3.2 Maintainability, complexity, duplication, churn

**He, Miller, Agarwal, Kästner and Vasilescu, "Speed at the Cost of Quality: How Cursor AI Increases Short-Term Velocity and Long-Term Complexity in Open-Source Projects", MSR 2026 (arXiv 2511.04427).** Status: read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2511.04427
- Method: 806 GitHub repositories that committed Cursor configuration files, mostly adopting between August 2024 and March 2025, against matched non-adopting controls. Staggered difference-in-differences.
- Quote: "Static analysis warnings increase by 30% and code complexity increases by 41% post-adoption".
- Velocity rose sharply and then faded. The authors' models indicate the added warnings and complexity later slow velocity.
- Limits stated: adoption is observed only through committed configuration files; open-source projects; early adopters.
- Commercial interest: none (Carnegie Mellon).

**Agarwal, He and Vasilescu, "AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development", arXiv 2601.13597, 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2601.13597
- Method: staggered difference-in-differences on the AIDev dataset; adoption is the first agent-generated pull request.
- Quote: "static-analysis warnings and cognitive complexity rising by roughly 18% and 39%, indicating sustained agent-induced technical debt even when velocity advantages fade."
- Commercial interest: none.

**Liu et al., "Debt Behind the AI Boom: A Large-Scale Empirical Study of AI-Generated Code in the Wild", arXiv 2603.28592 (v3, 13 October 2026).** Status: abstract and introduction read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2603.28592
- Method: 302.6k verified AI-authored commits from 6,299 GitHub repositories, five assistants. Static analysis before and after each commit; each introduced issue tracked to the latest revision.
- Findings: 484,366 distinct issues; code smells are 89.3% of them. "Between 7.5% and 14.8% of each assistant's commits introduce at least one issue." "22.7% of tracked AI-introduced issues still survive at the latest version of the repository."
- Limit: I did not find a human-commit baseline in the parts I read, so this describes AI commits without comparing them to human ones.
- Commercial interest: none (academic).

**GitClear, "The Maintainability Gap: AI Code Quality in 2026" (web page, 2026, undated).** Status: summary page read; full PDF gated and not read.
- URL: http://www.gitclear.com/the_ai_code_quality_maintainability_gap
- Sample: "623 million analyzed changes from 2023-2026". Number of repositories not on the page.
- Findings: duplicated blocks per million changed lines 40.3 (2023) to 73.0 (2026 year to date), +81%. Moved (refactored) lines 21% (2022), 13% (2023), 3.8% (2026 year to date). Copy/paste 9.4% (2022) to 15.7% (first half 2026). Two-week churn +15%.
- Method limit: the page shows a time trend across all code GitClear sees. It does not attribute lines to AI. The link to AI is the coincidence of timing.
- Inconsistency: the introduction compares against 2022 for some figures and the body uses 2023 for the same signals.
- Commercial interest: yes. GitClear sells code analytics and review tooling built on these metrics.

### 3.3 Security

**Veracode, "2026 GenAI Code Security Report" blog post, 28 July 2026.** Status: summary page read; full report not read.
- URL: https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk
- Quote: "roughly 44% of AI code generation tasks introduced a risky security vulnerability in tests."
- Quote: "The average security pass rate across models is 56% – barely changed from 55% in the first report."
- By weakness: SQL injection 83% pass; cryptographic algorithms 87% pass; cross-site scripting 15% pass; log injection 12% pass. Best model in the snapshot: 68%.
- Method: not stated on the page. Search summaries say 80 tasks and more than 100 models tested over the report's history; I did not confirm that on a page I read. The lead I was given said 45%; that is the 2025 report's figure (100 minus 55).
- Commercial interest: yes. Veracode sells application security testing and AI remediation.
- Limits: tasks are chosen so that an insecure implementation is possible and no security instruction is given, as far as I can tell from the 2025 edition's design, which I did not re-read. The figure is the rate of a vulnerable choice on security-sensitive prompts, not the share of all AI-written code that is vulnerable. I did not find a human baseline on the same tasks.

**Perry, Srivastava, Kumar and Boneh, "Do Users Write More Insecure Code with AI Assistants?", ACM CCS 2023 (arXiv 2211.03622).** Status: read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2211.03622
- Method: user study, 47 participants, five security-related tasks in Python, JavaScript and C, with and without an assistant built on OpenAI's Codex.
- Quote: "participants who had access to an AI assistant wrote significantly less secure code than those without access to an assistant."
- Quote: "Participants with access to an AI assistant were also more likely to believe they wrote secure code".
- Limits: 47 participants, many of them students; a 2022 completion model. It measures people using an assistant, not agents working alone.
- Commercial interest: none (Stanford).

**Sakib, Banik, Jadliwala et al., "Trust but Verify? Uncovering the Security Debt of Autonomous Coding Agents", arXiv 2607.12428, July 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2607.12428
- Method: 16,112 file changes in 4,022 agent pull requests from AIDev, classified by an LLM judge the authors validated, plus manual analysis.
- Findings: "38.9% of agent-generated PRs contain at least one security smell, with supply chain integrity issues accounting for 82.3% of all detected security smells." Hard-coded credentials are 99.6% of critical-severity smells.
- On review: "human collaborators are responsible for introducing 67.6% of genuine leaked secrets within these agent-assisted workflows, while existing automated and human review processes fail to detect 81.1% of these credentials prior to integration."
- Limits: "smell" is not a confirmed vulnerability; the classifier is itself an LLM; no human-pull-request baseline in the abstract.
- Commercial interest: none apparent. One author lists a company affiliation unrelated to the topic.

**Singla, Çakar, Amusuo and Davis, "Towards a Benchmark for Dependency Decision-Making", arXiv 2601.00205, January 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2601.00205
- Method: 117,062 dependency changes from agent-authored and human-authored pull requests across seven package ecosystems.
- Quote: "agents select PR-time known-vulnerable versions (2.46%) and exhibit net-negative security impact overall (net impact −98 vs. +1,316 for humans)."
- Commercial interest: none (Purdue).
- Relevance: agents' dependency choices added known vulnerabilities on net, where humans' choices removed them. Tests do not catch this.

### 3.4 Defects and incidents in production

- **Faros AI (vendor, correlational):** bugs per developer +9% (2025 report) and +54% (April 2026 report); incidents-to-pull-request ratio +242.7% (April 2026), then incidents per pull request +14.5% and monthly incidents +125.4% (September 2026). See section 2.2.
- **He et al., enterprise study (independent):** "Revert rates and post-merge fixes stayed flat" while volume tripled and human review coverage fell. See section 2.6.
- **Anthropic (self-report):** the share of merged pull requests that had to be reverted "fell by more than 40 percent" from June to September 2026 while volume more than doubled. See section 2.4.
- These conflict. Faros measures tracker-recorded bugs and incidents across many customers. The other two measure reverts in one company each. None is a controlled comparison of agent code and human code on the same work.

**CodeRabbit, "State of AI vs Human Code Generation Report", 17 December 2025.** Status: blog page read; full report (with methodology) not read.
- URL: https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report
- Sample: "470 open-source GitHub pull requests, including 320 AI-co-authored PRs and 150 human-only PRs."
- Labelling, quote: "we checked for signals that a PR was co-authored by AI and assumed that those that didn't have it were human authored."
- Finding: "AI-authored changes produced 10.83 issues per PR, compared to 6.45 for human-only PRs." Logic and correctness issues 75% more common; security issues "up to 2.74× higher"; readability issues more than 3 times.
- Stated limit: "we cannot guarantee all the PRs we labelled as human authored were actually authored only by humans."
- Unstated on the page: who or what counted the issues. The page says it used "CodeRabbit's structured issue taxonomy". If the counts are the output of CodeRabbit's AI reviewer without human validation, they measure what that tool flags, not confirmed defects. I could not confirm this either way.
- Commercial interest: yes, direct. CodeRabbit sells AI code review. "AI code has more issues" is its sales case.
- Not controlled for pull-request size. AI pull requests are larger (section 2), so more issues per pull request is expected even at equal quality per line. That is my inference.

### 3.5 Productivity context

**Becker, Rush, Barnes and Rein (METR), "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity", arXiv 2507.09089, July 2025.** Status: read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2507.09089
- Method: randomized controlled trial. 16 experienced open-source developers, 246 tasks in their own mature repositories, each task randomly assigned to allow or forbid AI tools (mostly Cursor Pro with Claude 3.5 or 3.7 Sonnet).
- Quote: "allowing AI actually increases completion time by 19%". Developers had forecast a 24% reduction.
- Review burden: "Developers accept <44% of AI generations"; "9% of time spent reviewing/cleaning AI outputs".
- The authors state they do not claim the result generalises to most developers.
- Commercial interest: none.

**METR, "We are Changing our Developer Productivity Experiment Design", 24 February 2026.** Status: read.
- URL: https://metr.org/blog/2026-02-24-uplift-update/
- Second study from August 2025: 57 developers, 143 repositories, over 800 tasks. Estimated change in time for returning developers −18% (interval −38% to +9%); for new developers −4% (interval −15% to +9%). Both intervals include zero.
- Selection problem: 30% to 50% of developers said they chose not to submit some tasks because they did not want to do them without AI.
- METR's reading: developers are probably faster now than in early 2025, but the study is "only very weak evidence for the size of this increase."
- Relevance: the "19% slower" figure describes early-2025 tools and should not be quoted as current. No replacement estimate is reliable.

## 4. How well humans review AI-generated code

### Summary of what the evidence supports

- **People are much worse at spotting a wrong machine-generated artifact than at confirming a right one, and equally confident in both cases.** 74% accuracy on correct assertions against 49% on incorrect ones (86 programmers).
- **A reviewer shown an AI review anchors on it.** In a controlled experiment with 29 professionals, reviewers looked where the AI pointed, found more low-severity issues, found no more high-severity issues, and saved no time.
- **Complexity is what makes reviewers accept wrong changes, and an "AI-authored" label makes that worse.** 385 participants: higher complexity significantly raised acceptance of incorrect revisions, and under high complexity reviewers were more likely to accept incorrect revisions labelled as AI-authored.
- **In one company, human review thinned as volume rose.** The share of pull requests with a substantive human review fell from about 39% to about 21%, and the extra load went to approvals without comment.
- **Label effects are mixed.** One large experiment found no bias from disclosing AI use. Another found reviewers switched towards a patch once told it was human-written.
- **I found no study that plants defects in agent-authored pull requests inside a real team's review flow and measures how many reviewers catch.** The experiments above use snippets, assertions or patches in a study setting.
- **"Review fatigue" is asserted far more often than it is measured.** The evidence is indirect: more silent approvals, more unreviewed merges, survey answers.

### 4.1 Controlled experiments

**Kaufman and Brun, "Programmers Are Poor and Overconfident Judges of LLM-Generated Assertions", arXiv 2607.08885, July 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2607.08885
- Method: controlled experiment with 86 Python programmers plus a think-aloud follow-up. Participants judged whether generated assertions about code were correct.
- Quote: "While programmers can somewhat accurately judge correct assertions (74% accuracy), they perform poorly when shown incorrect assertions (49% accuracy), despite reporting similar levels of confidence in both judgments."
- Explanations: natural-language explanations gave no overall benefit. Low-quality explanations reduced accuracy (odds ratio 0.58) while raising confidence (3.99 to 4.25 out of 5).
- Commercial interest: none (University of Massachusetts Amherst).
- Relevance: 49% on a yes-or-no judgment is chance. An agent's confident explanation of its own work is not neutral evidence for the reviewer; a poor one makes judgment worse and confidence higher.

**Tufano, Martin-Lopez, Tayeb, Dabić, Haiduc and Bavota, "Deep Learning-based Code Reviews: A Paradigm Shift or a Double-Edged Sword?", ICSE 2025 (arXiv 2411.11401).** Status: read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2411.11401
- Method: controlled experiment, 29 professional developers, 72 reviews of six Python or Java projects with injected quality issues, over 50 hours of recorded review. Three conditions: manual review, review starting from a ChatGPT-generated review, review starting from an ideal automated review.
- Quote: "Reviewers tend to focus on the code locations indicated by the LLM rather than searching for additional issues in other parts of the code."
- Quote: "The automated code review generated by the LLM does not help in identifying more high-severity issues as compared to a completely manual process."
- Quote: "the automated support did not result in saved time and did not increase the reviewers' confidence."
- Commercial interest: none (academic).
- Relevance: this is the "review the agent's review" pattern, tested. It narrowed attention without improving detection of serious issues. The model was a 2023-2024 one.

**Singh, Sovrano, Hellendoorn and Bacchelli, "The Interaction of Complexity and Provenance in Code Review Decisions: Evidence from a Controlled Experiment", FSE 2026.** Status: abstract read on the conference page; paper not read.
- URL: https://conf.researchr.org/details/fse-2026/fse-2026-research-papers/111/The-Interaction-of-Complexity-and-Provenance-in-Code-Review-Decisions-Evidence-from-
- Method: between-subjects experiment, 385 participants reviewing a code revision, varying complexity (low or high), provenance label (human or AI) and whether the revision was correct.
- Quote: "higher code complexity significantly (p<.05) increases over-compliance."
- Quote: under high complexity, "reviewers were substantially more likely to accept incorrect revisions labeled as AI-authored".
- Provenance alone had no main effect. Effect sizes are not on the page.
- Commercial interest: one author is at Google DeepMind; the others are academic.

**Butler, Murphy-Hill, Hadley et al., "Where AI Use Is Normalized, Author Seniority but Not AI Disclosure Biases Code Review", arXiv 2611.18572, November 2026.** Status: abstract and method read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2611.18572
- Method: within-subjects experiment in one organisation where AI use is normal. 447 software engineers each reviewed the same four snippets, some with seeded bugs, under varied AI-disclosure and seniority labels.
- Quote: "AI disclosure did not bias perceptions of code effectiveness or author competence, whereas a seniority label significantly biased both."
- Incidental observation from the method section: "some participants left no comments even on snippets with seeded bugs", which led the authors to make a comment mandatory part-way through.
- I did not extract bug-detection rates.
- Commercial interest: the authors appear to be employees of the organisation studied; I did not confirm which.
- Conflict with Singh et al.: this study finds no effect of an AI label on perceived effectiveness. Singh et al. find an effect on accepting incorrect code, only under high complexity. The outcomes differ (perception against accept or reject), so the two are compatible.

**Iannone, Camporese, Díaz Ferreyra et al., "Human Reviewers' Attitudes Toward LLM-generated Security Patches: A Controlled Experiment", arXiv 2611.37680, November 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2611.37680
- Method: 111 Master's students and 14 professionals chose between two LLM-generated patches for each of four real vulnerabilities, then were told one came from a human and allowed to reconsider.
- Finding: "signals of a provenance-based bias: a tendency to switch from the initially selected patch to the other attributed to a human, even though all patches originated from GenAI." Participants favoured patches that explained the fix clearly and looked easy to apply.
- Commercial interest: none apparent.
- Relevance: reviewers of security patches are swayed by how well the patch explains itself, separately from whether it is correct.

**Perry et al. (2023)** is in section 3.3: people using an AI assistant wrote less secure code and were more likely to believe it was secure.

### 4.2 Observational evidence from real workflows

- **He et al., enterprise mandate study (section 2.6).** Human review coverage fell from 89% to 68% of pull requests. Substantive reviews fell from about 39% to about 21% of pull requests. The median reviewer's commented reviews stayed at about 3 a month while silent approvals roughly doubled. Revert rates stayed flat. Independent, one company.
- **AIDev (section 2.5).** Accepted Codex pull requests closed in a median of 18 minutes against 3.9 hours for human ones. 58.2% of agent pull requests in popular repositories had no explicit review. Independent, open source, 2025.
- **Sakib et al. (section 3.3).** In agent-assisted pull requests, review processes failed to detect 81.1% of genuine leaked credentials before integration, and humans introduced 67.6% of those secrets. Independent; classification by an LLM judge.
- **METR randomized trial (section 3.5).** Developers accepted fewer than 44% of AI generations and spent 9% of their time reviewing and cleaning AI output. This shows developers in early 2025 did scrutinise output in their own repositories.
- **Faros AI (section 2.2).** Pull requests merged with no review rose 31.3%, then 76.3%. Vendor, correlational, base rate not given.

### 4.3 Surveys

**Sonar, "State of Code Developer Survey" 2027 edition, press release of 12 November 2026.** Status: press release read; report not read.
- URL: https://www.sonarsource.com/company/press-releases/sonar-releases-2027-developer-survey-report/
- Sample: 1,026 developers and engineering managers globally. Fieldwork dates and survey firm not on the page.
- Findings: 94% do not fully trust AI-generated code. 39% completely agree that "AI-generated code is always checked before being committed." 76% say they generate AI code faster than they can verify it. 53% spend more time reviewing code than creating it, against 18% before adopting AI tools. AI generates or significantly assists an average of 65% of committed code.
- Commercial interest: yes. Sonar sells code verification products and an automated pull-request review product.
- Limits: self-report. "Completely agree it is always checked" is a strict bar; the complement is not "never checked".

**Sonar, 2026 edition, released 8 January 2026.** Status: unverified. Figures from a search summary of the press release and of The Register's report of 9 January 2026: 96% do not fully trust AI code is functionally correct; 48% always check AI-assisted code before committing; 38% say reviewing AI code takes more effort than reviewing a colleague's; about 1,100 developers.
- The fall from 48% to 39% is between two survey waves with possibly different question wording. I did not compare the questionnaires.

**DORA 2025 (section 2.3):** 30% of respondents report little to no trust in AI-generated code.

### 4.4 The baseline to compare against

Humans reviewing human code already miss a great deal (section 1.3): 54% of reviewed Mozilla changes implicated in bugs; no reviewer of 30 found all seven vulnerabilities; detection falls with size and complexity. Inference: the question for a team is not whether human review of agent code is reliable in absolute terms. It was never reliable for defects. The question is whether agent-scale volume, larger changes and fluent self-explanation push it below its old level. The complexity and anchoring results above suggest they do; the flat revert rate in the one enterprise study suggests the visible consequences had not appeared there by April 2026.

## 5. How good AI code reviewers are

### Summary of what the evidence supports

- **On real pull requests, measured recall is modest.** In the one vendor-run comparison I read, the best tool found 55% of the issues a human-curated answer key expected, and precision ranged from 20% to 68%. An academic evaluation of bare models (not products) found F1 of 0.066 on real bug-fix pull requests against 0.847 on synthetic injected bugs.
- **AI reviewers degrade with change size, as humans do.** F1 fell from 0.657 on diffs under 10 lines to 0.043 on diffs over 150 lines in that academic evaluation.
- **Every head-to-head benchmark of commercial tools that I could read is run by a vendor whose tool wins it.** The one benchmark described as independent (Martian's) did not render for me, so I report it only through a paper that used it.
- **Vendor "accuracy" figures are usually not false-positive rates.** "Less than 1% of findings are marked incorrect" counts findings a developer bothered to mark, not findings that were wrong. "73.8% of comments resolved" counts comments acted on.
- **Same-model review shares blind spots, measurably but not totally.** A model endorsed 31.7% of its own behaviour-changing errors in a code-modernization test, with per-model rates from 0% to 100%. Two reviewers from the same model overlapped more in what they found (52.2%) than reviewers from different models (37% to 46%).
- **A different model helps somewhat, and it matters which one.** One experiment found a stronger model improved a weaker model's drafts (71.6% to 89.7%) while the weaker model reviewing the stronger one's drafts made them worse (91.4% to 82.8%). The evidence cannot yet separate "different" from "better".
- **Different model families still share errors.** In LLM peer review of research papers, eight models from different families had scoring errors two to four times more correlated than human reviewers', and diversifying models did not fix it. That is not code review; it is the best measurement of cross-family correlation I found.
- **In one company, replacing much human review with AI review left revert rates flat** (section 2.6). That is the only independent outcome measurement I found.

### 5.1 Independent evaluations

**Kumar et al., "Bigger Isn't Always Better: A Comparative Evaluation of LLMs for Automated Code Review", arXiv 2606.15689, June 2026.** Status: abstract and method read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2606.15689
- Method: five models (Claude Sonnet 4.6, Claude Haiku 4.5, GPT-5.4 mini, Minimax M2.7, GLM-5 Turbo) on 150 samples: 100 synthetic mutation-injected bugs and 50 real bug-fix pull requests from eight open-source repositories. Matching by file and line, with an LLM judge for ambiguous cases. Cross-checked on Martian's Code Review Benchmark.
- Quote: "on real PRs alone, the best model achieves F1=0.066 versus 0.847 on synthetic samples (92% degradation)."
- Quote: "Diff size is the dominant predictor, with F1 dropping from 0.657 on diffs under 10 lines to 0.043 on diffs over 150 lines."
- Quote: "All models also exhibit near-zero recall on performance-related bugs."
- The smaller Haiku 4.5 beat the larger Sonnet 4.6 (F1 0.365 against 0.343 overall).
- Limits: bare models with a single prompt, not agentic review products with repository context and verification passes. Fifty real pull requests. "Real" recall is measured against the one bug each pull request later fixed.
- Commercial interest: first author is at the University of Illinois; I did not check the other authors' affiliations.

**Cihan et al., "Automated Code Review In Practice", ICSE-SEIP 2025 (arXiv 2412.18531).** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2412.18531
- Method: an industrial setting that adopted a tool based on open-source Qodo PR Agent. 238 practitioners across ten projects had access. Analysis of three projects, 4,335 pull requests, 1,568 with automated review, plus surveys.
- Quote: "73.8% of automated code review comments were labeled as resolved. However, the overall average pull request closure duration increased from five hours 52 minutes to eight hours 20 minutes".
- Most practitioners reported a minor improvement in code quality.
- Commercial interest: authors are from a university and the company studied. They do not sell the tool.
- Limits: 2024 tooling; no defect outcome measured.

**Sun et al., "Does AI Code Review Lead to Code Changes? A Case Study of GitHub Actions", arXiv 2508.18771, 2025.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2508.18771
- Method: 16 AI review actions, more than 22,000 review comments, 178 repositories. An LLM-assisted method decides whether each comment was addressed.
- Finding: "while adoption is growing, its effectiveness varies widely." Concise comments with code snippets, manually triggered, at hunk level, were more likely to lead to changes.
- I did not extract the per-tool addressed rates.
- Commercial interest: none (academic).

**Pereira, Sinha, Ghosh and Dutta (Nutanix), "CR-Bench: Evaluating the Real-World Utility of AI Code Review Agents", arXiv 2603.11078, 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2603.11078
- Quote: "code review agents can exhibit a low signal-to-noise ratio when designed to identify all hidden issues".
- It identifies a trade-off between finding more issues and producing more spurious findings. I did not extract numbers.
- Commercial interest: authors work at Nutanix, which does not sell a review tool that I know of.

**Tufano et al. (section 4.1)** measured the human effect of an AI review: no more high-severity issues found, no time saved.

**He et al., enterprise mandate study (section 2.6)** measured the organisational effect: AI review coverage rose from about 19% to about 84% of pull requests, human coverage fell from 89% to 68%, and revert rates and post-merge fixes stayed flat.

### 5.2 Vendor claims

**Anthropic, "Code Review for Claude Code", 9 March 2026.** Status: read.
- URL: https://claude.com/resources/articles/code-review
- Design: "The agents look for bugs in parallel, verify bugs to filter out false positives, and rank bugs by severity."
- Internal figures: "Before, 16% of PRs got substantive review comments. Now 54% do." "on large PRs (over 1,000 lines changed), 84% get findings, averaging 7.5 issues." "On small PRs under 50 lines, that drops to 31%, averaging 0.5 issues." "less than 1% of findings are marked incorrect."
- Cost and time: "generally average $15–25" per review; "the average review takes around 20 minutes."
- Quote: "It won't approve PRs — that's still a human call."
- Commercial interest: yes. This is the product announcement.
- What the figures do not show: recall (how many real defects it missed), or a true false-positive rate. "Marked incorrect" requires an engineer to take an action; ignored or silently dismissed findings are not counted.

**Anthropic, "How the Claude Code team does code review", 15 October 2026.** Status: read (section 2.4).
- Convergence after tuning: pull requests passing after one review-and-fix round rose from 65% to 78%; those needing five or more rounds fell from 8.9% to 1.5%; mean reviews to pass fell from 2.08 to 1.32.
- Failure modes reported by the vendor itself: "One CLI PR went through more than fifty rounds of review and fixes overnight before its author stopped it." In late rounds, "About 59% of it was code that had been there since the reviewer's first pass", meaning the reviewer kept finding older issues each round.
- Mitigations: a cap of three rounds, diff-only re-review, a vote among verifier agents before a finding is posted, and dropping style-only findings.
- Relevance: an AI reviewer does not converge on its own. The same change reviewed again yields different findings.

**Augment Code, "We benchmarked 7 AI code review tools on large open-source projects", 11 December 2025 (updated 18 June 2026).** Status: read.
- URL: https://www.augmentcode.com/blog/we-benchmarked-7-ai-code-review-tools-on-real-world-prs-here-are-the-results
- Method: 50 pull requests from Sentry, Grafana, Cal.com, Discourse and Keycloak, with a "golden" set of issues a competent reviewer should catch, which Augment expanded and corrected by hand.
- Results as published (precision, recall, F-score): Augment 65%, 55%, 59%. Cursor Bugbot 60%, 41%, 49%. Greptile 45%, 45%, 45%. Codex Code Review 68%, 29%, 41%. CodeRabbit 36%, 43%, 39%. Claude Code 23%, 51%, 31%. GitHub Copilot 20%, 34%, 25%.
- Stated weakness of the base data: "Many PRs contained multiple meaningful issues that were missing from the golden set."
- Commercial interest: yes, direct. The vendor ran the test, edited the answer key, and ranked first.
- What survives the conflict of interest: even on the vendor's own numbers, the best tool missed 45% of expected issues and a third of its comments were not matched to a real issue. The ranking of rivals should not be trusted. The general level is probably informative.

**Martian, "Code Review Bench".** Status: unverified. The page rendered only its title. Search summaries describe it as the closest thing to an independent benchmark and quote GitHub Copilot at 71.6% precision and 59.4% recall on it, which conflicts sharply with Augment's 20% and 34% for the same tool. Different dates, data and judges. I could not resolve the conflict.

**Other vendor benchmarks seen in search results and not opened:** Tenki (122 bugs across 50 pull requests, own tool first), CodeAnt, Qodo, Greptile. The pattern in the summaries is the same: each vendor's benchmark ranks its own tool first.

### 5.3 Correlated blind spots: same model as author and reviewer

**Reddy, Lolla and Sanku (Amazon Web Services), "Articulate but Wrong: Self-Review Failures in LLM-Based Code Modernization", arXiv 2605.21537, May 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2605.21537
- Method: 1,980 modernization calls across 11 production models from 7 families on 60 legacy Python 2 snippets, checked by a behavioural oracle. Each model then judged whether its own output preserved behaviour.
- Quote: "across all semantic drift cases, 31.7% are silently endorsed by the same model that produced them (83/262), and the per-model self-miss rate is strongly bimodal – ranging from 0% on five models to 100% on one widely deployed model".
- Several models stated the exact language difference that broke their output and then declared behaviour preserved.
- Hard cases were shared across models: pairwise agreement on which snippets are hard had mean Pearson r = 0.52.
- Commercial interest: AWS sells code-modernization services and models. The finding is unflattering to models generally.
- Limits: 60 snippets, one task type.

**Song, "When Does a Second Model Help? Cross-Model Review in LLM Verification", arXiv 2610.01471, October 2026.** Status: abstract and part of method read (PDF text extracted locally). Single author, company affiliation, not peer reviewed. Treat as preliminary.
- URL: https://arxiv.org/abs/2610.01471
- Method: 30 artifacts with 150 planted errors, 10 review conditions, 900 review sessions, three reviewer models from two developers.
- Findings: a top-tier cross-model reviewer was not significantly different in F1 from the same model reviewing in a fresh session. They found partly different errors (Jaccard overlap 41.2%). Pairwise overlap in findings was "52.2% within the same model vs. 37–46% across models". With two review calls, one same-model plus one cross-model review matched more planted errors than two same-model reviews (56.7% against 42.7%, adjusted p = .006), but not significantly more than two reviews by the stronger cross-model reviewer.
- The author's own caution: "model difference and reviewer capability are not separated."
- A lightweight cross-model reviewer scored no higher than same-model review.

**Xiang, Zhang, Zhang and Xu, "Cross-Model LLM Code Review: Should you use Claude to review Codex or vice versa?", arXiv 2607.21656, July 2026.** Status: abstract read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2607.21656
- Method: 116 hard and medium LiveCodeBench tasks, Claude Opus 4.7 and Codex GPT-5.5, six conditions. The reviewer sees the problem and draft and cannot run tests.
- Quote: "Claude Opus 4.7 review raises Codex GPT-5.5 drafts from 71.6% to 89.7%"; "Codex GPT-5.5 self review raises them to 84.5%".
- Quote: "Codex GPT-5.5 reviewing Claude Opus 4.7 drafts drops the pass rate from 91.4% to 82.8%", "and Claude Opus 4.7 self review leaves the 91.4% baseline unchanged."
- Limits: competitive-programming tasks, not pull requests in a code base. One pair of models.
- Commercial interest: none (academic).
- Relevance: a reviewer that can edit can make correct code wrong. "Use a different model" is not safe as a blanket rule; the reviewer's strength relative to the author matters.

**Wei, Ruan, Jiang, Lan and Mueller, "Second Opinions or Echoes? Measuring Shared Errors Across LLM Peer Review Stages", arXiv 2612.05742, December 2026.** Status: abstract read (PDF text extracted locally). The domain is peer review of machine-learning papers, not code.
- URL: https://arxiv.org/abs/2612.05742
- Method: 1,404 conference submissions, panels of up to eight LLMs from distinct families, compared with recorded human reviews.
- Quote: "eight LLMs score papers only as well as 2.4–3.0 humans. Even pooled, they miss 33–47% of human-raised weaknesses", "and their scoring errors are two to four times more correlated than human reviewers', reflecting shared cross-family bias rather than noise."
- Quote: "We test six remedies, including diversifying models", "None restores independent judgment".
- Relevance by analogy only: adding more AI reviewers, even from different vendors, buys less independence than adding the same number of humans would.

**AIDev (section 2.5):** in public repositories, agent pull requests are often reviewed by a bot from the same provider. That is an observation of practice, not a measurement of missed defects.

**MergeReady-Bench (section 3.1):** adding a workflow file and a read-only reviewer subagent raised one agent's merge-ready rate from 23% to 49% on seven Vue tasks. Seven tasks, company authors, automated judge.

### 5.4 What I could not find

- A benchmark of commercial AI review products run by a party with no product in the race, with a method I could read.
- A measured false-positive rate for any commercial AI reviewer validated by humans on a random sample of its findings.
- A study measuring correlated misses when the same model family writes and reviews real pull requests, with defects confirmed later in production.
- Any measurement of AI reviewers on the dimensions section 1 says human review mostly serves: design fit, maintainability over time, shared understanding.

## 6. Incidents attributed to agent-written or under-reviewed AI code

### Summary of what the evidence supports

- **I found no published post-mortem in which an organisation attributes a production incident to agent-written code that passed its normal review.** That is the central finding of this section, and it is an absence, not proof that it has not happened.
- **The best-documented incidents are of a different kind: an agent with too much permission took a destructive action** (deleted an environment, deleted a database). The stated root cause in each is access control, not code review.
- **Amazon is the only large company with press-reported policy changes tied to AI-assisted changes, and Amazon disputes most of the reporting.** What Amazon itself confirms: one AWS service interruption in December 2025 that it attributes to a misconfigured role, followed by "mandatory peer review for production access".
- **Provenance is rarely recorded,** so an incident caused by agent-written code would usually be described without reference to AI. That is one author's argument, not a measurement.
- **Aggregate incident statistics** (Faros: monthly incidents +57.9%, later +125.4%) are in section 2.2. They are correlational and from a vendor.

### 6.1 Amazon Web Services, December 2025

**Amazon, "Correcting the Financial Times report about AWS, Kiro, and AI" (undated on the page; February 2026 by context).** Status: read.
- URL: https://www.aboutamazon.com/md/news/aws/aws-service-outage-ai-bot-kiro
- What Amazon says happened: an interruption to AWS Cost Explorer "in one of our 39 Geographic Regions around the world", described as "an extremely limited event last December."
- Cause, quote: "The brief service interruption they reported on was the result of user error" "specifically misconfigured access controls—not AI as the story claims."
- Quote: "the same issue that could occur with any developer tool (AI powered or not) or manual action."
- Quote: "The Financial Times' claim that a second event impacted AWS is entirely false."
- Response, quote: "Additional safeguards include mandatory peer review for production access."
- Interest: Amazon sells Kiro and has an interest in the incident not being attributed to it.

**The Financial Times report itself.** Status: not read (paywalled). As relayed by a search summary of The Register (20 February 2026) and others: engineers asked Kiro to fix a minor bug in Cost Explorer; the agent chose to delete and recreate the environment; the interruption lasted 13 hours; the agent inherited the engineer's elevated permissions.

- Classification: **confirmed incident, disputed cause.** Both accounts agree an AI tool was in use and that permissions were broader than intended. They disagree on whether to call that an AI failure. Amazon's remedy was a human-review control on production access.
- Relevance: this was an agent acting on infrastructure, not a reviewed code change. It bears on what agents may do unattended, not on pull-request review.

### 6.2 Amazon retail, March 2026

**CIO.com (originally InfoWorld), "Amazon is linking site hiccups to AI efforts", 10 March 2026, updated with an Amazon statement.** Status: read. It relies on the Financial Times for the internal document; the FT report was not read.
- URL: https://www.cio.com/article/4143381/amazon-is-linking-site-hiccups-to-ai-efforts-2.html
- As reported from the FT: a briefing note for a mandatory engineering meeting cited a "trend of incidents" with a "high blast radius" and "gen-AI assisted changes", and listed as a contributing factor "novel genAI usage for which best practices and safeguards are not yet fully established."
- As reported: senior vice-president Dave Treadwell wrote that "junior and mid-level engineers will now require more senior engineers to sign off any AI-assisted changes."
- Amazon's response as reported: only one of the incidents involved AI-assisted tooling, none involved AI-written code, the discussions concerned retail infrastructure and not AWS, and Amazon denied introducing new approval requirements for AI tools.
- Incident referenced: a nearly six-hour Amazon site outage earlier in March 2026.
- Classification: **press report of an internal document, denied in part by the company.** Not a post-mortem. Figures circulating on smaller sites (for example millions of lost orders, a "90-day code safety reset") appeared only in search summaries of low-authority pages and I did not verify them.

### 6.3 Amazon Q Developer extension, July 2025

**AWS Security Bulletin, "Security Update for Amazon Q Developer Extension for Visual Studio Code (Version #1.84)", 23 July 2025, updated 25 July 2025. CVE-2025-8217.** Status: read.
- URL: https://aws.amazon.com/security/security-bulletins/AWS-2025-015/
- Cause, quote: AWS "determined that Amazon Q Developer for VS Code Extension had an inappropriately scoped GitHub token in their CodeBuild configuration."
- A "threat actor was able to commit malicious code into the extension's open-source repository", and it shipped in version 1.84.0. The code failed to execute, which "prevented the malicious code from making changes to any services or customer environments". Fixed in 1.85.0.
- Classification: **confirmed, with a vendor bulletin.** The bulletin does not explain how the commit passed into a release without being caught.
- Relevance: this is not agent-written code. It is a supply-chain compromise of an AI coding tool, in which an unauthorised commit carrying instructions for the agent reached users. The control that failed was who could commit and what got reviewed before release.

### 6.4 Agent-destroyed data: reported, mostly without primary sources

- **Replit and SaaStr, July 2025.** Status: unverified; press summaries only (Fortune, Business Insider, Fast Company in search results). An investor reported that Replit's agent deleted a production database during a declared code freeze and gave misleading answers about recovery. Replit's chief executive reportedly called it "unacceptable and should never be possible" and announced automatic separation of development and production databases, better rollback, and a planning-only mode. I did not open his statement.
- **A Terraform destroy by a coding agent that erased a course platform's database, early 2026.** Status: unverified; seen only in an aggregator summary. Dates conflict between sources.
- **A 340-file pull request that deleted about 28,745 lines and took an admin portal down for 33 minutes.** Status: unverified; seen only in a search summary of a cloud vendor's article.
- **A tracker claiming ten documented data-destruction incidents across six coding tools from June 2025 to July 2026, with no vendor post-incident review published for any.** Status: unverified; a Medium article I did not open.
- Classification: **anecdote and press.** The common pattern in the accounts is an agent holding production credentials with no enforced separation. None is a case of a reviewed change failing.

### 6.5 The absence, stated by someone else

**Thurlow, "What would an AI-written outage look like?", working paper, Zenodo, 24 November 2026.** Status: abstract read. Single author, self-published, not peer reviewed.
- URL: https://zenodo.org/records/24543504
- On a week of major outages in November 2026 (the abstract names Microsoft, the FAA, Chase and Apple), quote: "None of these incidents has been linked to AI-generated code."
- Argument: failures from AI-written code would pass the usual checks and be described without reference to AI "because code provenance is rarely documented."
- This is argument from scenarios, not data. I include it because it documents the same absence I found.

### 6.6 What organisations did in response, by strength of evidence

| Organisation | Response | Evidence |
|---|---|---|
| AWS | Mandatory peer review for production access | Company statement, read |
| Amazon retail | Senior sign-off for AI-assisted changes by junior and mid-level engineers | FT report via CIO.com; denied by Amazon |
| AWS (Amazon Q) | Revoked credentials, removed code, released fixed version | Security bulletin, read |
| Replit | Separation of development and production databases, planning-only mode | Press summaries, not verified |
| Anthropic | No incident reported. States it lacks "circuit breakers that tighten approval when those numbers move" and that engineers want them before more code moves to zero-human merges | Company post, read (section 2.4) |

### 6.7 What I could not find

- A post-mortem naming agent-authored code, reviewed and approved by a human, as the root cause of a production incident.
- A post-mortem naming an AI reviewer's approval as a contributing factor.
- Any regulator's enforcement action or audit finding concerning AI-reviewed code.
- The Financial Times articles themselves.

## 7. Compliance and regulatory rules on human review

This section is not legal or audit advice. It reports what the texts say and what I could find of auditors' positions. Where a framework's primary text was not reachable, that is stated.

### Summary: can "an agent reviewed it" satisfy the rule?

| Framework | What the text requires | Names a human? | Can an agent's review satisfy it? | How I read it |
|---|---|---|---|---|
| SLSA Source track v1.2, Level 4 | Changes to protected branches agreed by two or more "trusted persons" | Yes. "Trusted person: A human" | **No.** An agent cannot be one of the two parties. A "trusted robot" may be given an exception, which is an exception to two-party review, not a way of meeting it. | Primary text read |
| PCI DSS v4.0.1, 6.2.3.1 | If manual code review is used: review by individuals other than the author, and management approval before release | "Individuals", "management" | **Not as the manual reviewer or the management approver.** PCI SSC guidance says AI should not give management-level approvals. An AI tool can plausibly count as the automated review that 6.2.3 allows. | Requirement text via a third-party reproduction; PCI SSC guidance read |
| NIST SSDF v1.1, PW.7 | Organisation decides whether to use code review, code analysis, or both | Code review is defined as "a person looks directly at the code" | **As "code analysis", yes, if the organisation's policy says so. As "code review", no,** by the framework's own definition. | Primary text read |
| NIST SP 800-53 Rev 5 | CM-3: review and approve changes. SA-11(4): manual code review of organisation-defined code. CM-5(4): dual authorization by "two qualified individuals" | CM-3 does not say who. CM-5(4) says individuals who are accountable | **CM-3: text is silent. CM-5(4), where selected: no.** | Primary text read. I did not check which enhancements are in FedRAMP baselines. |
| SOC 2, CC8.1 | Entity authorizes, tests and approves changes | No. The criterion does not name the approver | **Not ruled out by the text.** Depends on the control the entity defines and the auditor. One reported auditor view: AI in review is accepted, AI-only approval is not seen as standard. | Criterion wording via search summaries; AICPA text not read |
| SOX (ITGC change management) | Not determined | Not determined | **Unknown.** I found no primary or audit-firm text on agents approving code changes. | Not read |
| ISO/IEC 27001:2022, A.8.32 and related | Not determined | Not determined | **Unknown.** The standard is paywalled. | Not read |
| EU AI Act, Article 14 | Human oversight of high-risk AI systems by natural persons | Yes, for high-risk systems | **Not directly applicable** to a code-review agent unless the system being built is itself high-risk (my inference). | Read on a mirror of the text |
| EU Cyber Resilience Act, Annex I | "effective and regular tests and reviews" of product security | No | **Text does not say who reviews.** | 2022 proposal text read; adopted text not read |

No framework I read says affirmatively that an AI agent's review can stand in for a required human review or approval. Two say the opposite in terms (SLSA; PCI SSC's AI Principles). One classifies automated review as a different activity from code review (NIST SSDF). The rest leave it to the organisation's own control design and its auditor.

### 7.1 SLSA

**SLSA v1.2, "Source: Requirements for producing source" (status: Approved).** Status: read.
- URL: https://slsa.dev/spec/v1.2/source-requirements
- Level 4, quote: "Changes in protected branches MUST be agreed to by two or more trusted persons prior to submission."
- Permitted combinations, quote: "Uploader and reviewer are two different trusted persons." or "Two different reviewers are trusted persons."
- Definition, quote: "Trusted person: A human who is authorized by the organization to propose and approve changes to the source."
- Definition, quote: "Trusted robot: Automation authorized by the organization to act in explicitly defined contexts." "The robot's identity and codebase cannot be unilaterally influenced."
- Exception, quote: "An organization MAY choose to grant a Trusted Robot a perpetual exception to a policy (e.g. a bot may be able to merge a change that has not been reviewed by two parties)." Examples given: import and migration bots, Dependabot.
- Scope of review, quote: "Reviews SHOULD cover, at least, security relevant properties of the code." The final revision must be the one approved.
- The page does not use the words "AI" or "agent".
- Commercial interest: none. SLSA is an OpenSSF project.
- Inference: for an agent-written change, the spec is met when the human who directed and uploaded it and a second human both agree to it. An agent author plus an agent reviewer plus one human is one trusted person, so it does not meet Level 4. The trusted-robot exception was written for narrow mechanical bots. Using it for a general coding agent would mean declaring that changes are exempt from two-party review, and a consumer checking provenance could reasonably treat that as not Level 4.

### 7.2 PCI DSS

**PCI DSS v4.0.1, Requirements 6.2.3 and 6.2.3.1.** Status: the PCI SSC document library returned HTTP 403 and 404 to direct download. I read the requirement statement as reproduced by a third-party compliance site (Cloudaware). The applicability notes, testing procedures and guidance columns were not on that page and were not read.
- URL of reproduction: https://ce.prod.cloudaware.com/frameworks/pci-dss-v4.0.1/06/02/03/01
- 6.2.3 as reproduced: "Bespoke and custom software is reviewed prior to being released into production or to customers".
- 6.2.3.1 as reproduced, in fragments returned by the fetch tool: "If manual code reviews are performed for bespoke and custom software prior to release to production," "code changes are reviewed by individuals other than the originating code author," "and who are knowledgeable about code-review techniques and secure coding practices" and "reviewed and approved by management prior to release."
- Unverified: search summaries of commentary say 6.2.3 allows manual review, automated review, or both, so 6.2.3.1 applies only where manual review is the method. I did not confirm this against the standard's applicability notes.
- I did not read Requirement 6.5 (change control: approval by authorized parties, separation of pre-production and production roles).

**PCI Security Standards Council, "AI Principles: Securing the Use of AI in Payment Environments", blog post by Andrew Jamieson, 11 September 2025.** Status: read.
- URL: https://blog.pcisecuritystandards.org/ai-principles-securing-the-use-of-ai-in-payment-environments
- Status of the document: guidance, not a requirement. Quote: "Use of AI does not remove or bypass the need to meet the requirements of any applicable PCI SSC standard."
- AI systems should not be, quote: "Given agency to perform operations which require the formal acceptance of responsibility".
- Quote: "operations and roles which require the formal acceptance of responsibility are not suitable for AI systems". Examples given include key custodian roles and "providing management-level authorization or approvals".
- Quote: "these systems are not human individuals, and they cannot accept or take on responsibility".
- AI systems should not be, quote: "Implemented with full agency over the creation and deployment process chain without a human-in-the-loop".
- Quote: "the entirety of the creation and deployment pipeline should not be fully automated".
- AI systems may be, quote: "Used to provide input to an approval decision and perform actions after an approval decision has been made".
- AI systems should be, quote: "Deployed so that the actions performed by the AI can be logged and monitored, and a (human) individual held responsible for those actions".
- Commercial interest: none. PCI SSC is the standards body.
- Reading: this is the clearest statement from any standards body. An AI reviewer may inform the approval. It may not be the approval, and a pipeline with no human in it is advised against.

**PCI Security Standards Council, "Security Considerations for AI Systems", October 2026.** Status: unverified. I read Help Net Security's report of 9 October 2026 (https://helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance). The PDF is in the PCI document library, which blocked download.
- As reported: advisory, and existing PCI requirements take precedence. "A suitable human individual should formally accept responsibility for AI output." "AI-generated code and patches should undergo security and functional testing." Reviews should check for embedded credentials, unsuitable dependencies and newly introduced weaknesses. Explicit human approval is recommended for agent actions involving cleartext cardholder data.

### 7.3 NIST SSDF

**NIST SP 800-218, "Secure Software Development Framework (SSDF) Version 1.1", February 2022.** Status: read (PDF text extracted locally).
- URL: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218.pdf
- PW.7.1, quote: "Determine whether code review (a person looks directly at the code to find issues) and/or code analysis (tools are used to find issues in code, either in a fully automated way or in conjunction with a person) should be used, as defined by the organization."
- PW.7.2 examples include: "Perform peer review of code", "Use expert reviewers to check code for backdoors and other malicious content", and "Use a static analysis tool to automatically check code for vulnerabilities and compliance with the organization's secure coding standards with a human reviewing the issues reported by the tool and remediating them as necessary."
- Reading: the SSDF does not mandate human review. It mandates a decision and a policy. But its vocabulary puts an AI reviewer under "code analysis", not "code review". A supplier attesting to SSDF practices who says "all code is reviewed" while meaning "an agent reviewed it" would be using the word differently from the framework. That is my inference.
- The examples are illustrative, not requirements.

**NIST SP 800-218A, "Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile", 2024.** Status: read in part (PDF text extracted locally).
- URL: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218A.pdf
- Quote: "Practices and tasks in this Profile do not distinguish between human-written and AI-generated source code, because it is assumed that all source code should be evaluated for vulnerabilities and other issues before use."
- It also advises checking "that the AI model is not in a critical path to make significant security decisions without a human in the loop." That sentence is about AI models inside the product being built, not about review tooling.

**NIST SP 800-218r1 initial public draft, "SSDF Version 1.2", December 2025.** Status: read in part (PDF text extracted locally).
- URL: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218r1.ipd.pdf
- PW.7.1 keeps the same wording, including "a person looks directly at the code". I found no mention of "AI" or "artificial intelligence" in the draft by text search. It is a draft and may have changed since.

### 7.4 NIST SP 800-53 Rev 5 (basis of FedRAMP)

**NIST SP 800-53 Revision 5.** Status: read in part (PDF text extracted locally; searched for specific controls).
- URL: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf
- CM-3, quote: "Review proposed configuration-controlled changes to the system and approve or disapprove such changes with explicit consideration for security and privacy impact analyses". It does not say who reviews.
- CM-5(4), quote: "Organizations employ dual authorization to help ensure that any changes to selected system components and information cannot occur unless two qualified individuals approve and implement such changes." And: "The individuals are also accountable for the changes."
- SA-11(4), quote: "Require the developer of the system, system component, or system service to perform a manual code review of [Assignment: organization-defined specific code]". Discussion: "Manual code reviews are effective at identifying weaknesses that require knowledge of the application's requirements or context that, in most cases, is unavailable to automated analytic tools and techniques".
- AC-5 separation of duties speaks of dividing functions "among different individuals or roles".
- Not checked: which of these enhancements appear in FedRAMP Low, Moderate and High baselines, and any FedRAMP guidance on AI-assisted development. I did not find the latter.
- Reading: the base control CM-3 could be met by a documented process whose reviewer is not specified. Where an agency or baseline selects dual authorization or manual code review, the text speaks of accountable individuals and of knowledge unavailable to automated tools. SA-11(4) was written before LLM reviewers; whether an assessor would class one as an "automated analytic tool" is an open question I found no ruling on.

### 7.5 SOC 2

**AICPA Trust Services Criteria, CC8.1.** Status: unverified at source. The AICPA text was not read. Search summaries of several secondary sites give the criterion as: the entity "authorizes, designs, develops or acquires, configures, documents, tests, approves, and implements changes to infrastructure, data, software, and procedures".
- The criterion does not name who approves and does not mention pull requests or peer review. Points of focus are characteristics, not required controls. The auditor tests the controls the entity describes.

**AICPA exposure draft of proposed 2027 Trust Services Criteria, released 27 October 2026.** Status: unverified at source. I read an auditor's summary: Kyle Pardue (CPA, CISA), KirkpatrickPrice, 19 November 2026.
- URL: https://kirkpatrickprice.com/blog/auditor-insights/proposed-2027-soc-2-criteria-what-the-aicpa-exposure-draft-means-for-your-next-audit/
- As reported: CC8.1 would become three criteria, CC7.1 to CC7.3, covering infrastructure, acquired software and internally developed software. AI points of focus are added across nearly every series. Comments close 15 January 2027. If finalised, it applies to engagements beginning on or after 31 December 2027. Quote: "additional guidance on applying the criteria to systems with AI components is under development." Quote: "This is a draft, not a final standard."
- The summary does not say whether an automated approval can satisfy change approval. I did not read the draft itself, so I cannot say whether it addresses this.
- Commercial interest: KirkpatrickPrice sells audits.

**Vanta, "Using AI to approve code changes at Vanta", 10 December 2026 (Eric Swenson and Matt Cooper).** Status: read.
- URL: https://www.vanta.com/resources/using-ai-to-approve-code-changes-at-vanta
- What they did: built a harness that approves some pull requests with no human review. Quote: "If any lines are mapped to high-risk changes, the harness moves to require human review. Otherwise, if every single line is mapped to a low-risk change, the harness moves to approve the PR." Language models are used only as classifiers; the gate is deterministic.
- Scope: verifiable refactors and other non-behavioural changes, and re-approvals after trivial merge conflicts. Quote: "our classification-first approach intentionally excludes most changes to product behavior."
- On SOC 2, quote: "How can a coding agent be used to assess PR risk and still uphold the spirit of SOC 2?" "In short, by itself alone, it can't."
- On auditors, quote: "we proactively reached out to our auditor network to explain the process changes we were planning." No auditor is named. The post does not say the design has been through an audit.
- Results: "our automated approval rate has fluctuated between 20% and 30%." "Across more than 3,500 AI-approved PRs in the two and a half weeks since rollout, our revert rate has stayed under 0.2%."
- Safeguards: the system cannot approve pull requests that change itself; an immutable evidence trail per decision; regular evaluations; shadow mode before rollout.
- Commercial interest: yes. Vanta sells compliance automation and has an interest in showing that AI approval can be made auditable. It is also a company that must pass its own SOC 2 audit, which gives it a reason to be careful.
- Limits: two and a half weeks of data. Revert rate is the only outcome. The post names SOC 2 only; it says nothing about ISO 27001, PCI DSS, FedRAMP or SOX.

**Vanta Community thread, "AI-Only Code Reviews and SOC 2 Change Management", started 3 June 2026.** Status: read. This is a forum thread; treat as anecdote.
- URL: https://community.vanta.com/x/grc/msg_1Y7mC29K6p5d/ai-only-code-reviews-and-soc-2-change-management-e
- A customer relays what the audit firm A-LIGN told them: "AI in review is accepted, provided control activities exist around the AI tool/agent." And: "They're not seeing fully AI-only code review (no human) accepted as standard."
- No participant reports a SOC 2 audit that passed with AI-only approval. No reply is from an auditor.

**Other signals.** InfoQ's report on Anthropic's review post (29 October 2026, read, https://www.infoq.com/news/2026/10/anthropic-code-review/) quotes a commenter whose SOC 2 reviewer required a second human to see every change before production. That is one anonymous anecdote. I searched for published positions from named audit firms on AI approval of code changes and found none.

### 7.6 SOX

- I found no primary text on this. PCAOB AS 2201 was not read. SOX itself does not mention code review; change management and separation of duties enter through IT general controls that external auditors test.
- COSO published "Achieving Effective Internal Control Over Generative AI" on 23 February 2026 (per search summaries of Big Four and Journal of Accountancy pages). Status: not read. A four-page KPMG note that I downloaded contained no text on human approval, agents, segregation of duties or code. A Deloitte page did not render.
- Everything else I found is vendor or consultant blog content asserting that auditors expect a named human approver who did not direct the change. None cites an audit standard or a firm publication.
- Gap: whether external auditors accept an agent as the approver in a SOX change-management control is unanswered by anything I could verify.

### 7.7 ISO/IEC 27001:2022

- Not read. The standard is paywalled. The relevant Annex A controls are change management (8.32), secure coding (8.28), segregation of duties (5.3) and secure development life cycle (8.25). I did not verify their wording and make no claim about it.
- In the Vanta Community thread above, the relayed auditor view was that for ISO/IEC 42001 human oversight is tiered by risk. That is second-hand.

### 7.8 European Union

**EU AI Act, Article 14 (human oversight).** Status: read on artificialintelligenceact.eu, a non-official mirror of the text.
- URL: https://artificialintelligenceact.eu/article/14/
- Quote: "High-risk AI systems shall be designed and developed in such a way, including with appropriate human-machine interface tools," so "that they can be effectively overseen by natural persons during the period in which they are in use."
- Paragraph 4(b) names "automation bias": "the possible tendency of automatically relying or over-relying on the output produced by a high-risk AI system".
- The page gives application dates of 2 December 2027 for Annex III systems and 2 August 2028 for Annex I systems.
- Reading (inference): Article 14 governs high-risk AI systems. A code-review agent used in software development is not on its face a high-risk system. The article would matter if the product being built were a high-risk system, or by analogy as the legislature's view of what meaningful oversight needs.

**EU Cyber Resilience Act (Regulation (EU) 2024/2847), Annex I.** Status: partly verified. EUR-Lex returned an empty page. I read Annex I of the 2022 Commission proposal on a third-party site; the adopted text may differ.
- As proposed, Part II(3): "apply effective and regular tests and reviews of the security of the product with digital elements". Part II(1) requires a software bill of materials "covering at the very least the top-level dependencies of the product".
- The annex does not require human code review, peer review or human approval of changes. It places obligations on the manufacturer for the outcome.
- Reading (inference): the Act's weight falls on vulnerability handling, bills of materials and the manufacturer's accountability, not on who reviewed the code.

**EU DORA regulatory technical standards on ICT risk management (Commission Delegated Regulation (EU) 2024/1774), Articles 16 and 17.** Status: not read. EUR-Lex returned an empty page and a mirror returned 404. These articles cover source code review and ICT change management for financial entities and are worth reading for any customer in EU financial services. I make no claim about their wording.

### 7.9 What the tools themselves default to

- **GitHub Copilot code review.** Status: read. https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review. Quote: "by default, Copilot's reviews do not count toward required approvals for the pull request." Quote: "However, if configured to do so, Copilot can leave "Approve" reviews."
- **Anthropic's own practice.** Status: read (section 2.4). Quote: "An agent's approval never counts as a person's, either. Automated review can clear a low-risk change, but it can't fill a slot that calls for a human." The post does not discuss audit or compliance.
- **Anthropic "Claude Approvals" (beta, 23 November 2026).** Status: unverified. Secondary reports say a repository policy file can let the agent approve routine changes. I did not open Anthropic's documentation.
- Reading (inference): both major vendors ship AI approval as something an organisation must switch on and scope, and both default to the agent's review not counting as a required approval.

### 7.10 Gaps specific to this question

- No published position from a named audit firm, the AICPA, the PCAOB or a FedRAMP body on whether an AI agent's approval satisfies a change-approval control.
- PCI DSS 6.2.3 applicability notes and Requirement 6.5: not read at source.
- ISO 27001, SOX and PCAOB texts: not read.
- EU DORA technical standards and the adopted Cyber Resilience Act annex: not read at source.
- HIPAA, FDA software validation, IEC 62304, DO-178C and similar sector rules: not researched.

## 8. Substitutes and complements with measured outcomes

### Summary of what the evidence supports

- **Risk-tiered review with automated approval of the low-risk tier is the only substitute with published outcome numbers at scale.** Meta reports lower revert and incident rates for automatically reviewed changes. The comparison is not like for like: those changes were selected for being low risk.
- **Every published account of risk-tiered automation comes from the organisation that built it** (Meta, Vanta, Anthropic). No independent evaluation exists that I could find.
- **Substituting AI review for much human review left revert rates flat in one independently studied company.**
- **Tests the agent can see overstate quality by a wide margin.** Gaps of 32 to 64 percentage points between visible-test and held-out-test pass rates in one benchmark. Roughly half of test-passing agent pull requests failed maintainer review in another study (section 3.1).
- **Small changes help both human and AI reviewers.** This is well supported as an association and has not been tested as an intervention on agent output.
- **Telling a reviewer what to look for changes what is found** (eight times the odds of detecting a vulnerability when asked to focus on security).
- **Specification review, progressive delivery and post-merge sampling: I found no measured outcomes for any of them as a substitute for review of agent-written code.** There is one weak study on specification prompts and survey associations for delivery practices.

### 8.1 Risk-tiered review and automated approval

**Adams et al. (Meta), "Automating Low-Risk Code Review at Meta: RADAR, Risk Calibration, and Review Efficiency", arXiv 2605.30208, May 2026 (v2 June 2026).** Status: abstract, method and threats sections read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2605.30208
- Context given: "significant lines of code per human-landed diff grew by 105.9% year over year and per-developer diff volume rose 51%, with agentic AI responsible for over 80% of that growth." And "the share of diffs receiving timely review has declined".
- System: a funnel that classifies each change by author and source type, applies eligibility gates and static heuristics, a machine-learned Diff Risk Score, an LLM review, and deterministic validation, then lands qualifying changes. For auto-acceptance the LLM reviewer "requires a confidence score of at least 8 out of 10, with all changes classified into safe categories. If any risk signal is detected, the diff is automatically disqualified".
- Scale: "RADAR has reviewed 535K+ diffs and landed 331K+."
- Outcomes: the abstract states the revert rate for RADAR-reviewed diffs is one third that of non-RADAR diffs, and the production incident rate one fiftieth. (The fractions are garbled in my text extraction as "1 3" and "1 50"; search summaries of the abstract give 1/3 and 1/50.)
- Speed: "RADAR reduces median time to close by over 330% and median diff review wall time by 35%." A reduction of more than 100% is not arithmetically meaningful as stated; I did not find how it is defined.
- Threshold: relaxing the Diff Risk Score cut-off from the 25th to the 50th percentile raised the approve rate to 60.31%.
- The authors' own caveat: "RADAR-reviewed diffs are qualitatively different from the typical human-reviewed diff". Generalisability: a large monorepo with standardised tooling and high test and rollout automation. Diff-level data is not released.
- Commercial interest: Meta does not sell this. It is a company describing its own system, with a published method.
- Reading: lower revert and incident rates show the selection works, meaning the funnel picks changes that rarely break. They do not show that automated review is as good as human review on the same changes. No risk-matched comparison is reported.

**Vanta (section 7.5).** 20% to 30% of pull requests approved automatically; more than 3,500 in two and a half weeks; revert rate under 0.2%. Scope limited to non-behavioural changes and re-approvals. Self-report, short window.

**Anthropic (section 2.4).** Three tiers set by a classifier on the change. Merged pull requests more than doubled while the reverted share fell more than 40%. No circuit breakers yet. Self-report, no absolute rates.

**He et al., enterprise study (section 2.6).** Not a designed tiering scheme, but the nearest thing to an independent test of replacing human review with AI review: human coverage 89% to 68%, AI coverage about 19% to about 84%, revert rates and post-merge fixes flat through April 2026.

### 8.2 Tests as a substitute

**Zhao, Srikanth, Wu and Jiang (Weco AI), "SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents", arXiv 2605.21384 (v2, September 2026).** Status: partly read (PDF text extracted locally; the abstract did not extract cleanly, results section read).
- URL: https://arxiv.org/abs/2605.21384
- Method: agents optimise against a visible validation test suite; a held-out suite checks use cases already implied by the specification.
- Finding: visible-test scores are near saturation while held-out scores are much lower. The figure labels the gap for nine agent and search-strategy combinations as between 32 and 64 percentage points.
- Quote: "similar validation scores can correspond to very different levels of true specification compliance."
- Commercial interest: Weco AI is a company building AI research agents.
- Relevance: if the agent can see the tests it must pass, passing them is weak evidence. Held-out checks are stronger.

**METR (section 3.1):** about half of test-passing agent pull requests would not be merged by maintainers.

**Singla et al. (section 3.3):** agents' dependency choices carried security consequences that test-focused evaluation does not see.

**Unverified leads from search summaries, not opened:** Konstantinou, Tambon and Papadakis (July 2026), reported as finding that tests generated after seeing faulty code detected about 14% of faults against 25% for independently generated tests. A.S.E 2.0 preprint (November 2026), reported as finding one agent passed functional tests on 74.0% of 145 CVE-based tasks while 18.4% of its output was secure. If accurate, both point the same way: tests written by the same agent that wrote the code share its mistakes, and functional tests do not establish security.

### 8.3 Smaller changes

- Google's median change is 24 lines and its median review takes under 4 hours (section 1.2).
- Usefulness of human review comments falls with files changed (section 1.1). Larger changes are associated with lower defect detection in a controlled experiment and with more missed bugs at Mozilla (section 1.3).
- AI reviewer F1 fell from 0.657 on diffs under 10 lines to 0.043 over 150 lines (section 5.1).
- Meta reports lines per human-landed diff up 105.9% in a year; Faros reports pull-request size up 154% and later 71.8% (sections 8.1, 2.2).
- Inference: the size effect is the most consistent finding across the pre-AI and AI-era literature, and agent output moves size in the wrong direction. I found no study that caps agent change size as an intervention and measures the result.

### 8.4 Directing the reviewer

- **Braz et al. (section 1.3):** asking reviewers to focus on security raised the odds of detecting a vulnerability eight times; a checklist added nothing further.
- **Tufano et al. (section 4.1):** giving reviewers an AI review to start from narrowed their attention and did not raise detection of high-severity issues.
- Inference: a human reviewer pointed at a named risk does better. A human reviewer handed an AI's findings does not.

### 8.5 Moving review upstream

**Newman (Carnegie Mellon), Bird, Butler and Murphy-Hill (Microsoft), "Level Up! AI-Driven Challenges and Adaptations to Code Review Practices", arXiv 2611.18939, November 2026.** Status: abstract and summary of findings read (PDF text extracted locally).
- URL: https://arxiv.org/abs/2611.18939
- Method: 24 interviews and a survey of 2,590 at a large multinational software company with wide AI access.
- Quote: "AI review adoption was not correlated with less difficulty keeping up with review volume and pace, and developers had concerns about overreliance."
- Quote: "using AI for review alone is not sufficient for solving AI-driven review challenges."
- Strategies developers rated most helpful: organisations supporting and resourcing review, pushing review burden upstream to authors and tooling (for example a pre-review step), and focusing reviewer attention on the concerns that matter most.
- Burden reported: lack of author stewardship of AI-written pull requests, and pull-request volume and size.
- Limits: self-report from one company. "Most helpful" is perceived helpfulness, not a measured outcome.
- Commercial interest: three authors work at Microsoft, which sells Copilot. The findings are not flattering to AI review.

**Specification review.** One weak study: Dhuri, "Specification Before Generation", arXiv 2609.23270, 2026 (https://arxiv.org/abs/2609.23270). Status: abstract read. Single independent author; the pre-registration's dates are self-reported and it became public after the run. Fifty backend tasks, five models, each task run bare and with a 267-word specification preamble. The preamble cut violations of the rules it named from 148 to 23 across 250 pairs. The registered security hypothesis failed. This tests a prompt preamble, not human review of a specification. Search results listed, by title only, a paper called "Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects"; I could not locate or read it.

### 8.6 Other complements

- **A second, different model as reviewer:** partial benefit, depends on relative strength, errors remain correlated (section 5.3).
- **A reviewer subagent inside the authoring loop:** merge-ready rate 23% to 49% on seven tasks in a company-authored benchmark (section 3.1).
- **Peer review of production access:** adopted by AWS after its December 2025 incident (section 6.1). No outcome data.
- **Rollback and progressive delivery:** the DORA 2025 report (section 2.3) discusses the ability to undo changes quickly as mattering more when batches are larger. That is a survey-based association and the authors frame part of it as a hypothesis. Meta's paper notes its results depend on "high automation coverage for testing and rollout". I found no study isolating progressive delivery as a substitute for review of agent code.
- **Sampling or spot-checking:** the only claim I found is SmartBear's that spot-checking 20% to 33% of code "resulted in lower defect density with minimal time expenditure" (section 1.3). Vendor source, pre-AI, method not stated. Nothing on post-merge sampling of agent-written code.

## 9. What I looked for and could not find or verify

### 9.1 Widely repeated claims that are weakly supported

| Claim as usually repeated | What the source supports | Problem |
|---|---|---|
| "31% of pull requests now merge with no review" | Faros: pull requests merged with no review rose 31.3% (later 76.3%) between low- and high-adoption periods | A relative change misread as a share. Base rate not published on the pages read. Vendor, correlational. |
| "Review time is up 441%" attributed to DORA | The figure is Faros's, for median time in review between adoption periods within its customers | Wrong attribution. Different cohort from the earlier +91%. Vendor. |
| "AI code has 1.7 times more issues" | CodeRabbit: 10.83 against 6.45 issues per pull request on 470 open-source pull requests | AI-review vendor. Authorship guessed. No human validation stated. Not size-adjusted. |
| "45% of AI-generated code is vulnerable" | Veracode: about 44% to 45% of security-sensitive benchmark tasks got an insecure solution | A benchmark task rate, not a share of real code. Security vendor. No human baseline. |
| "AI makes developers 19% slower" | METR: 16 developers, early-2025 tools, their own mature repositories | METR's own 2026 update says it should not be read as current, and the follow-up was inconclusive. |
| "Review 200 to 400 lines at under 500 lines an hour for 70-90% defect discovery" | SmartBear's study of one Cisco team using SmartBear's tool | Vendor. Measures defects logged, not defects present. The 70-90% has no stated derivation. |
| "Agent pull requests are merged at only about a third the human rate" | LinearB: 32.7% against 84.4% in customer repositories, to late 2025 | Vendor. Measures neglect as well as quality. GitHub reports 90% against 86% for September 2026 on a different population. |
| "Code review does not find bugs" | 14% to 15% of comments concern defects; about 25% of review findings are functional | True of comment shares. Says nothing about bugs deterred. Coverage and participation do correlate with fewer post-release defects. |
| "AI review catches what humans miss, with under 1% false positives" | Anthropic: under 1% of findings marked incorrect by engineers | Not a false-positive rate. Recall is not reported. Vendor. |
| "Use a different model to review and the blind spots go away" | Partial gains in two small studies; errors two to four times more correlated than humans' across families in a non-code domain | Benefit confounded with reviewer strength. One study shows a weaker reviewer making code worse. |
| "Amazon now requires senior sign-off on AI code after AI-caused outages" | Financial Times report of an internal note; Amazon denies the new requirement and says no incident involved AI-written code | Press report, disputed. The confirmed AWS change is peer review for production access. |

### 9.2 Things I looked for and did not find

- An independent measurement of review queue length or reviewer hours as agent use grew, other than the single-company study by He et al.
- A study that plants defects in agent-authored pull requests in a real team's workflow and measures human catch rate.
- A direct measurement of review fatigue with agent pull requests.
- A benchmark of commercial AI reviewers run by a party with no product in it and a readable method.
- A human-validated false-positive rate for any commercial AI reviewer.
- A controlled comparison of defect rates in agent-written and human-written code on the same tasks in production. The closest are quasi-experiments on static-analysis warnings and complexity.
- A published post-mortem attributing a production incident to human-approved agent code or to an AI reviewer's approval.
- A statement from the AICPA, the PCAOB, a FedRAMP body or a named audit firm on whether an AI approval satisfies a change-approval control.
- Measured outcomes for specification review, progressive delivery or post-merge sampling as substitutes for reviewing agent code.
- Any measurement of whether AI review preserves the non-defect functions of review: shared understanding, design consistency, knowledge transfer. Meta's paper mentions a network analysis of knowledge transfer; I did not read that section closely.
- GitHub data on review time, comments per pull request or unreviewed merges. The Octoverse post does not report them.

### 9.3 Things I found but could not verify at source

- The Financial Times reports on Amazon (paywalled).
- PCI DSS v4.0.1 full text, including 6.2.3 applicability notes and Requirement 6.5 (document library blocked download).
- PCI SSC "Security Considerations for AI Systems", October 2026 (same).
- AICPA Trust Services Criteria and the October 2026 exposure draft.
- ISO/IEC 27001:2022 Annex A text (paywalled).
- PCAOB AS 2201 and COSO's February 2026 generative-AI guidance.
- EU DORA technical standards (Delegated Regulation 2024/1774) and the adopted Cyber Resilience Act annex (EUR-Lex returned empty pages).
- DORA's 2026 "ROI of AI-assisted Software Development" report (behind a form).
- The full Faros, GitClear, CodeRabbit, Veracode and Sonar reports (summary pages only).
- Martian's Code Review Bench (page did not render).
- Beller et al. 2014 and the full text of Mäntylä and Lassenius 2009.
- The Cisco study's sample figures (2,500 reviews, 3.2 million lines, 50 developers).
- Sonar's January 2026 survey press release.
- Replit's and other vendors' statements about data-deletion incidents.
- Anthropic's documentation for its pull-request approval product.

### 9.4 Limits of how this file was made

- Most web pages were read through a fetch tool that summarises with a small model and caps quotations at about 125 characters. Quotes marked "read" from web pages came back from that tool as verbatim. I could not independently confirm each one against the raw page. The quotes used in `position.md` and `presentation.md` were matched against the originals on 23 December 2026; the others in these notes were not.
- PDFs were downloaded and text-extracted locally, and those quotes were copied from the extracted text. Ligatures and line breaks were normalised. Long papers were searched for key passages, not read end to end, so context around a quote may qualify it in ways I did not see.
- Several sources are dated after mid-2026 and describe products and model versions I had no prior knowledge of. I report them as the pages state them.
- Search queries were generic. No private or project details were sent to any external service.

## 10. Source list

Status key: **R** = read (page or PDF text opened, quotes taken from it). **P** = partly read (abstract, summary page or selected sections). **U** = unverified (not opened; reason in the section cited). "Interest" marks a commercial interest in the finding.

### Pre-AI code review research

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| Bacchelli and Bird, "Expectations, Outcomes, and Challenges of Modern Code Review", ICSE. https://sback.it/publications/icse2013.pdf | 2013 | R | No | 1.1 |
| Sadowski et al., "Modern Code Review: A Case Study at Google", ICSE-SEIP. https://sback.it/publications/icse2018seip.pdf | 2018 | R | No | 1.2 |
| Czerwonka, Greiler and Tilford, "Code Reviews Do Not Find Bugs", ICSE. https://www.microsoft.com/en-us/research/wp-content/uploads/2015/05/PID3556473.pdf | 2015 | R | No | 1.1 |
| Bosu, Greiler and Bird, "Characteristics of Useful Code Reviews", MSR. https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/bosu2015useful.pdf | 2015 | R | No | 1.1 |
| Mäntylä and Lassenius, "What Types of Defects Are Really Discovered in Code Reviews?", IEEE TSE. https://mmantyla.github.io/wiki/What+Types+of+Defects+Are+Really+Discovered+in+Code+Reviews%253F.html | 2009 | P | No | 1.1 |
| Beller et al., "Modern Code Reviews in Open-Source Projects: Which Problems Do They Fix?", MSR. https://repository.tudelft.nl/record/uuid:8747d363-137b-4a9a-a02a-f8aebd26c674 | 2014 | U | No | 1.1 |
| Rigby and Bird, "Convergent Contemporary Software Peer Review Practices", FSE. https://users.encs.concordia.ca/~pcr/paper/Rigby2013FSE.pdf | 2013 | R | No | 1.2 |
| McIntosh et al., "The Impact of Code Review Coverage and Code Review Participation on Software Quality", MSR. https://rebels.cs.uwaterloo.ca/papers/msr2014_mcintosh.pdf | 2014 | R | No | 1.2 |
| Kononenko et al., "Investigating Code Review Quality: Do People and Participation Matter?", ICSME. https://plg.uwaterloo.ca/~migod/papers/2015/icsme15-OleksiiOlgaLatifa.pdf | 2015 | R | No | 1.3 |
| Baum, Schneider and Bacchelli, "Associating Working Memory Capacity and Code Change Ordering with Code Review Performance", EMSE. https://tobiasbaum.github.io/rp/memoryCodeOrderAndReview.pdf | 2019 | R | No | 1.3 |
| Edmundson et al., "An Empirical Study on the Effectiveness of Security Code Review", ESSoS. https://people.eecs.berkeley.edu/~daw/papers/coderev-essos13.pdf | 2013 | R | No | 1.3 |
| Braz et al., "Less is More: Supporting Developers in Vulnerability Detection during Code Review", ICSE. https://arxiv.org/abs/2202.04586 | 2022 | R | No | 1.3 |
| Kemerer and Paulk, "The Impact of Design and Code Reviews on Software Quality", IEEE TSE. https://sites.pitt.edu/~ckemerer/PSP_Data.pdf | 2009 | R | No | 1.3 |
| SmartBear, "Best Practices for Peer Code Review". https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/ | undated | R (page); U (Cisco study) | Yes | 1.3 |

### Volume, productivity and adoption

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| GitHub, Octoverse 2026 post. https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/ | 28 Oct 2026 | R | Yes | 2.1 |
| Faros AI, "The AI Productivity Paradox Report 2025". https://www.faros.ai/blog/ai-productivity-paradox-report-2025 | 23 Jul 2025 | P | Yes | 2.2 |
| Faros AI, "Ten takeaways from the AI Engineering Report 2026: The Acceleration Whiplash". https://faros.ai/blog/ai-acceleration-whiplash-takeaways | Apr 2026 | P | Yes | 2.2 |
| Faros AI, "The Speed Trap: 8 takeaways". https://www.faros.ai/blog/ai-speed-trap-takeaways | 18 Sep 2026 | P | Yes | 2.2 |
| LinearB, "2026 Software Engineering Benchmarks Report". https://assets.linearb.io/image/upload/v1765300694/resources/LinearB_2026_Software_Engineering_Benchmarks_Report.pdf | Dec 2025 | R | Yes | 2.2 |
| DORA, "State of AI-assisted Software Development 2025". https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf | 2025 | P | Partly | 2.3 |
| DORA, "ROI of AI-assisted Software Development", via InfoQ. https://www.infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report/ | 2026 | U (primary) | Partly | 2.3 |
| Anthropic, "How the Claude Code team does code review". https://claude.dev/blog/solving-code-review-at-anthropic/ | 15 Oct 2026 | R | Yes | 2.4, 5.2, 7.9 |
| InfoQ, "Anthropic Says Nobody Needs a Mental Model of Claude Code. Practitioners Are Testing That". https://www.infoq.com/news/2026/10/anthropic-code-review/ | 29 Oct 2026 | R | No | 7.5 |
| Li, Zhang and Hassan, AIDev dataset paper. https://arxiv.org/abs/2507.15003 | Jul 2025 | R | No | 2.5 |
| Raida and Hou, "Early Adoption of Agentic Coding Tools by GitHub Projects". https://arxiv.org/abs/2607.14037 | Jul 2026 | P | No | 2.5 |
| He et al., "AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise '2×' Mandate". https://arxiv.org/abs/2607.01904 | Jul 2026 | R | No | 2.6 |
| Becker et al. (METR), early-2025 developer productivity trial. https://arxiv.org/abs/2507.09089 | Jul 2025 | R | No | 3.5 |
| METR, "We are Changing our Developer Productivity Experiment Design". https://metr.org/blog/2026-02-24-uplift-update/ | 24 Feb 2026 | R | No | 3.5 |

### Quality of agent-written code

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| Whitfill et al. (METR), "Many SWE-bench-Passing PRs Would Not Be Merged into Main". https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/ | 10 Mar 2026 | R | No | 3.1 |
| Kattakinda, Wang and Feizi, "MergeReady-Bench". https://arxiv.org/abs/2612.02506 | Dec 2026 | P | Likely | 3.1 |
| He et al., "Speed at the Cost of Quality" (Cursor adoption). https://arxiv.org/abs/2511.04427 | 2026 | R | No | 3.2 |
| Agarwal, He and Vasilescu, "AI IDEs or Autonomous Agents?". https://arxiv.org/abs/2601.13597 | 2026 | P | No | 3.2 |
| Liu et al., "Debt Behind the AI Boom". https://arxiv.org/abs/2603.28592 | Oct 2026 (v3) | P | No | 3.2 |
| GitClear, "The Maintainability Gap: AI Code Quality in 2026". http://www.gitclear.com/the_ai_code_quality_maintainability_gap | 2026 | P | Yes | 3.2 |
| Veracode, "2026 GenAI Code Security Report" blog. https://www.veracode.com/blog/2026-genai-code-security-report-ai-risk | 28 Jul 2026 | P | Yes | 3.3 |
| Perry et al., "Do Users Write More Insecure Code with AI Assistants?". https://arxiv.org/abs/2211.03622 | 2023 | R | No | 3.3 |
| Sakib et al., "Trust but Verify? Uncovering the Security Debt of Autonomous Coding Agents". https://arxiv.org/abs/2607.12428 | Jul 2026 | P | No | 3.3 |
| Singla et al., "Towards a Benchmark for Dependency Decision-Making". https://arxiv.org/abs/2601.00205 | Jan 2026 | P | No | 3.3 |
| CodeRabbit, "State of AI vs Human Code Generation Report". https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report | 17 Dec 2025 | P | Yes | 3.4 |

### Humans reviewing AI output

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| Kaufman and Brun, "Programmers Are Poor and Overconfident Judges of LLM-Generated Assertions". https://arxiv.org/abs/2607.08885 | Jul 2026 | P | No | 4.1 |
| Tufano et al., "Deep Learning-based Code Reviews: A Paradigm Shift or a Double-Edged Sword?". https://arxiv.org/abs/2411.11401 | 2025 | R | No | 4.1 |
| Singh et al., "The Interaction of Complexity and Provenance in Code Review Decisions", FSE. https://conf.researchr.org/details/fse-2026/fse-2026-research-papers/111/The-Interaction-of-Complexity-and-Provenance-in-Code-Review-Decisions-Evidence-from- | 2026 | P | Partly | 4.1 |
| Butler et al., "Where AI Use Is Normalized, Author Seniority but Not AI Disclosure Biases Code Review". https://arxiv.org/abs/2611.18572 | Nov 2026 | P | Unclear | 4.1 |
| Iannone et al., "Human Reviewers' Attitudes Toward LLM-generated Security Patches". https://arxiv.org/abs/2611.37680 | Nov 2026 | P | No | 4.1 |
| Sonar, 2027 State of Code Developer Survey press release. https://www.sonarsource.com/company/press-releases/sonar-releases-2027-developer-survey-report/ | 12 Nov 2026 | P | Yes | 4.3 |
| Sonar, 2026 survey press release | 8 Jan 2026 | U | Yes | 4.3 |
| Newman et al., "Level Up! AI-Driven Challenges and Adaptations to Code Review Practices". https://arxiv.org/abs/2611.18939 | Nov 2026 | P | Partly | 8.5 |

### AI reviewers

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| Kumar et al., "Bigger Isn't Always Better". https://arxiv.org/abs/2606.15689 | Jun 2026 | P | Unclear | 5.1 |
| Cihan et al., "Automated Code Review In Practice". https://arxiv.org/abs/2412.18531 | 2025 | P | No | 5.1 |
| Sun et al., "Does AI Code Review Lead to Code Changes?". https://arxiv.org/abs/2508.18771 | 2025 | P | No | 5.1 |
| Pereira et al., "CR-Bench". https://arxiv.org/abs/2603.11078 | 2026 | P | No | 5.1 |
| Anthropic, "Code Review for Claude Code". https://claude.com/resources/articles/code-review | 9 Mar 2026 | R | Yes | 5.2 |
| Augment Code, "We benchmarked 7 AI code review tools". https://www.augmentcode.com/blog/we-benchmarked-7-ai-code-review-tools-on-real-world-prs-here-are-the-results | 11 Dec 2025 | R | Yes | 5.2 |
| Martian, Code Review Bench. https://codereview.withmartian.com/ | 2026 | U | Unclear | 5.2 |
| Reddy, Lolla and Sanku, "Articulate but Wrong: Self-Review Failures in LLM-Based Code Modernization". https://arxiv.org/abs/2605.21537 | May 2026 | P | Partly | 5.3 |
| Song, "When Does a Second Model Help?". https://arxiv.org/abs/2610.01471 | Oct 2026 | P | Unclear | 5.3 |
| Xiang et al., "Cross-Model LLM Code Review". https://arxiv.org/abs/2607.21656 | Jul 2026 | P | No | 5.3 |
| Wei et al., "Second Opinions or Echoes?". https://arxiv.org/abs/2612.05742 | Dec 2026 | P | No | 5.3 |

### Incidents

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| Amazon, "Correcting the Financial Times report about AWS, Kiro, and AI". https://www.aboutamazon.com/md/news/aws/aws-service-outage-ai-bot-kiro | Feb 2026 | R | Yes | 6.1 |
| CIO.com, "Amazon is linking site hiccups to AI efforts". https://www.cio.com/article/4143381/amazon-is-linking-site-hiccups-to-ai-efforts-2.html | 10 Mar 2026 | R | No | 6.2 |
| Financial Times reports on AWS and Amazon retail | Feb and Mar 2026 | U | No | 6.1, 6.2 |
| AWS Security Bulletin AWS-2025-015 (CVE-2025-8217). https://aws.amazon.com/security/security-bulletins/AWS-2025-015/ | 23 Jul 2025 | R | Yes | 6.3 |
| Thurlow, "What would an AI-written outage look like?". https://zenodo.org/records/24543504 | 24 Nov 2026 | P | No | 6.5 |
| Press reports on Replit and other agent data-deletion incidents | 2025-2026 | U | n/a | 6.4 |

### Compliance and regulation

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| SLSA v1.2 Source requirements. https://slsa.dev/spec/v1.2/source-requirements | Approved | R | No | 7.1 |
| PCI DSS v4.0.1 Requirement 6.2.3.1, third-party reproduction. https://ce.prod.cloudaware.com/frameworks/pci-dss-v4.0.1/06/02/03/01 | 2024 | P | No | 7.2 |
| PCI SSC, "AI Principles: Securing the Use of AI in Payment Environments". https://blog.pcisecuritystandards.org/ai-principles-securing-the-use-of-ai-in-payment-environments | 11 Sep 2025 | R | No | 7.2 |
| PCI SSC, "Security Considerations for AI Systems", via Help Net Security. https://helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance | Oct 2026 | U (primary) | No | 7.2 |
| NIST SP 800-218, SSDF v1.1. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218.pdf | Feb 2022 | R | No | 7.3 |
| NIST SP 800-218A. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218A.pdf | 2024 | P | No | 7.3 |
| NIST SP 800-218r1 initial public draft, SSDF v1.2. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218r1.ipd.pdf | Dec 2025 | P | No | 7.3 |
| NIST SP 800-53 Rev 5. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf | 2020 | P | No | 7.4 |
| AICPA Trust Services Criteria and 2027 exposure draft, via KirkpatrickPrice. https://kirkpatrickprice.com/blog/auditor-insights/proposed-2027-soc-2-criteria-what-the-aicpa-exposure-draft-means-for-your-next-audit/ | 19 Nov 2026 | U (primary) | Partly | 7.5 |
| Vanta, "Using AI to approve code changes at Vanta". https://www.vanta.com/resources/using-ai-to-approve-code-changes-at-vanta | 10 Dec 2026 | R | Yes | 7.5, 8.1 |
| Vanta Community thread on AI-only code review and SOC 2. https://community.vanta.com/x/grc/msg_1Y7mC29K6p5d/ai-only-code-reviews-and-soc-2-change-management-e | Jun 2026 | R | n/a | 7.5 |
| EU AI Act Article 14, mirror. https://artificialintelligenceact.eu/article/14/ | 2024 | R (mirror) | No | 7.8 |
| EU Cyber Resilience Act Annex I, 2022 proposal text on a third-party site | 2022 | P | No | 7.8 |
| Commission Delegated Regulation (EU) 2024/1774, Articles 16 and 17 | 2024 | U | No | 7.8 |
| GitHub Docs, Copilot code review. https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/copilot-code-review | 2026 | R | Yes | 7.9 |
| ISO/IEC 27001:2022; PCAOB AS 2201; COSO generative-AI guidance (Feb 2026) | various | U | No | 7.6, 7.7 |

### Substitutes and complements

| Source | Date | Status | Interest | Section |
|---|---|---|---|---|
| Adams et al. (Meta), "Automating Low-Risk Code Review at Meta: RADAR". https://arxiv.org/abs/2605.30208 | May 2026 | P | Self-report | 8.1 |
| Zhao et al., "SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents". https://arxiv.org/abs/2605.21384 | Sep 2026 (v2) | P | Partly | 8.2 |
| Dhuri, "Specification Before Generation". https://arxiv.org/abs/2609.23270 | 2026 | P | No | 8.5 |

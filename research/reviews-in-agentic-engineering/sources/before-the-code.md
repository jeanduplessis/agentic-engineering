# Sources: before the code (briefs, specs and plans)

Collected on 2026-12-22 for the "before the code" discussion. Most of the material on moving review upstream is already in the other notes:

- `review-positions.md`, "Position D: move human review upstream" and the replacements table.
- `human-judgment.md`, sections 5.1 ("Upstream") and 5.4 ("Upstream doubts").
- `evidence.md`, section 8.5 ("Moving review upstream").

This file adds what those notes were thin on. Web pages were read through a summarising fetch tool, so quotes are as that tool returned them.

## What these sources add

1. **The strongest case for reviewing plans is leverage.** A mistake in research or in a plan multiplies into far more wrong code than a mistake in one line of code [B1].
2. **The strongest case against full up-front specs comes from someone who tried the tools.** The specs were long, repetitive and tedious to review, the workflow was too heavy for small changes, and the agent did not follow everything in them [B2].
3. **There is still no measurement of spec or plan review as a replacement for code review.** One large study finds no defect reduction where a specification artefact is present, but it mostly measured links to tickets [B3].

## Source records

**[B1]** Dex Horthy, "No Vibes Allowed: Solving Hard Problems in Complex Codebases", AI Engineer Code 2025 (talk). Talk page: https://ai.engineer/talks/rmvDxxNubIg-context-engineering-for-complex-codebases . Third-party summary: https://dev.to/ametel01/advanced-context-engineering-for-coding-agents-11p7

- Claim: work in three phases (research, plan, implement) with a human reviewing the research and the plan, because errors there cost the most.
- As summarised by others: a wrong line of research leads to thousands of wrong lines of code, and a wrong line in a plan to hundreds. Another write-up gives "hundreds" and "dozens". The ranking is consistent across summaries; the numbers are not.
- Status: **not read at source.** Search summaries of third-party write-ups only. No transcript found, so do not quote the wording.
- Read alongside Horthy's August 2026 interview (`review-positions.md` [S38]), where he says plan review alone is not enough and the answer "is not stop reading the code". The best-known advocate of plan review holds that it complements reading and does not replace it.
- Commercial interest: HumanLayer sells tooling for this workflow.

**[B2]** Birgitta Böckeler, "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl", martinfowler.com, 15 October 2025. https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html

- First-hand trial of three spec-driven development tools. Sorts the approach into three levels: spec-first, spec-anchored, spec-as-source.
- On the generated spec files: "They were repetitive, both with each other, and with the code that already existed." "Overall they were just very verbose and tedious to review."
- Quote: "To be honest, I'd rather review code than all these markdown files."
- On small changes: "it quickly became clear that the workflow was like using a sledgehammer to crack a nut." A useful tool would need "a few different core workflows, for different sizes and types of changes."
- On adherence: "I frequently saw the agent ultimately not follow all the instructions."
- On control: "The past has shown that the best way for us to stay in control of what we're building are small, iterative steps".
- Status: read (through the fetch tool).
- Limits: tools and models as of October 2025. Adherence to instructions depends on the model. The finding that long specs are tedious for a person to review does not.

**[B3]** Brenn Hill, "Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects: An Empirical Test of Spec-Driven Development Claims", ESEM 2026, LIPIcs vol. 394, pp. 84:1–84:20, 5 October 2026. https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84

- This is the paper `evidence.md` section 8.5 listed by title only.
- Method, from the abstract as summarised: 88,052 pull requests in 119 open-source repositories; propensity score matching, SZZ defect tracing, within-developer comparisons and twelve robustness checks; five hypotheses taken from vendor claims.
- Result: none of the five hypotheses is supported. Specification artefacts show no defect reduction and no clear rework benefit. Their raw association with defects is explained by task complexity.
- Important limit: the artefacts measured are mostly references to tracking issues and tickets, because no repository in the sample commits spec-tool output. The paper says adoption of spec-driven tools "remains untested".
- Status: abstract read as a summary (the fetch tool would not reproduce it verbatim). The PDF body could not be extracted on this machine.
- Single independent author. Peer-reviewed venue.

## Found but not read

- InfoQ, "When Spec-Driven Development Pays Off". https://infoq.com/articles/when-spec-driven-development-pays-off . Reported in search results to describe a small controlled study of people judging whether AI-written code diverges from the agreed design. The page returned no content.
- IEEE Computer Society, "Specification-Driven Agentic Software". https://www.computer.org/publications/tech-news/research/specification-driven-agentic-software . Reported in search results to argue for one human approval before code is written. Returned HTTP 403.

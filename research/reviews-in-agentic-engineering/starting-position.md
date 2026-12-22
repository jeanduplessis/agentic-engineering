# Starting position

Captured from interview answers on 2026-12-21, before any outside research was shared. It records where the thinking began, so later changes are visible. Wording is condensed from spoken answers.

## Human judgment

**When a human needs to be involved**

- Major changes to the underlying code: architecture changes, framework or technology swaps.
- High-impact areas, such as payments.
- Anything where a gap between intention and execution could be catastrophic.
- Any decision that is not a two-way door: one that commits us to a direction we can't easily reverse.

**Where intervention has actually been needed**

- Only where the agent's output didn't match the intent, including agents taking the easy path over what was wanted.
- This is mostly a context or instruction problem. With alignment up front, there has rarely been a need to tell the agent its output was wrong.

**Whether the need shrinks as models improve**

- The set of things a human must judge will shrink as models become more capable.
- What matters more is what the agent hands the human: a set of proofs that the work was done and matches the intent of the brief or issue. The human passes judgment on those proofs.
- Some proofs may become unnecessary, but most will remain for the foreseeable future regardless of model capability.

## Review

**What review protects**

- Alignment: the team moving in the same direction and making choices consistent with business and project goals.
- Architectural soundness. Without review, changes snowball into a "Frankenstein" that is hard to maintain, hard to change, and paints the team into a corner.
- It is mostly not about whether the code is correct.

**Whether humans should read the code**

- Humans should not have to read the code. Models are good enough that syntax is not what matters.
- What matters: whether it solves the right problem, solves it correctly, and is maintainable.
- Humans should not act as linters for style and quality.

**Own practice**

- Reads little agent-written code. Scans to see where changes were made and what decisions the agent took.
- The aim is to understand what changed, why and how, and to be comfortable with the direction.
- Does not check each function's logic or performance; those are verified in other ways.

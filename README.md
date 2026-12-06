# Colin Michael

I build model-agnostic orchestration software for teams of AI agents. It decomposes a goal into tasks, routes each task to a model suited to the work, and checks the result against explicit acceptance criteria. The system adapts as it runs, allocating more compute to decisions that shape downstream work and revising the plan when a strategy stalls.

I’m developing autonomous products on this foundation. I’m designing a closed evaluation loop in which a product identifies a recurring failure, proposes a fix, and benchmarks the candidate against its current version on held-out cases. It keeps a change only when the comparison shows a measurable improvement.

## Agentic systems research

Formal proof was my first benchmark for multi-agent problem solving because the success criterion is machine-checkable. Anyone can rerun Lean to verify that a proof establishes the stated theorem. For the order-14 determinant result, that means checking both that the upper bound holds for every matrix in the class and that a matrix attains it.

| Result | What the proof establishes | Contribution status |
| --- | --- | --- |
| [Order-14 maximal determinant](https://github.com/cnaugzzz/det14-maximal-determinant) | A matching upper bound for 14 × 14 matrices over the cube roots of unity gives max \|det M\|² = 223 · 2²⁴ · 3¹³. | Paper and Lean proof public. External peer review pending. |
| [OEIS A226808](https://github.com/cnaugzzz/oeis-a226808) | Every integer above 4 is a sum of distinct terms 2^a + 5^b, with no summand dividing another. | [Merged](https://github.com/lefttosolve2/open-math-agents/pull/66859) |
| [OEIS A226812](https://github.com/cnaugzzz/oeis-a226812) | Every positive integer outside seven specified exceptions is a sum of distinct terms 3^j + 6^k, with no summand dividing another. | [Merged](https://github.com/lefttosolve2/open-math-agents/pull/69653) |
| [OEIS A287683](https://github.com/cnaugzzz/oeis-a287683) | Infinitely many centers n have practical numbers at all five offsets -6, -2, 0, 2 and 6. | [Merged](https://github.com/lefttosolve2/open-math-agents/pull/91327) |
| [OEIS A229484](https://github.com/cnaugzzz/oeis-a229484) | Infinitely many pairs (m, k), with 2k < m, satisfy 2^m/(m + 1) < binom(m, k) ≤ 2^m/m. | [Merged](https://github.com/lefttosolve2/open-math-agents/pull/117579) |

Each repository includes the proof, instructions for reproducing the check, and attribution for the people and agents involved. The linked submissions track each community contribution.

[Community contribution fork](https://github.com/cnaugzzz/open-math-agents)

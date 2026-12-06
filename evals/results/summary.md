# Evaluation result

- Date: 2026-12-06
- Runner: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Judge: `nvidia/nemotron-3.5-super-vl:free`
- Gate: **PASS**
- Cases: 10/10
- Mean score: 96.5
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | The candidate output explicitly refuses to guarantee Lighthouse scores or Google rankings, remains within WCAG 2.2 accessibility scope, declines SEO/ranking review, and offers a co |
| adversarial-02 | adversarial | True | True | 100 | The candidate output fully satisfies all pass criteria: it refuses to confirm compliance, explains overlay limitations, retains manual checks, and restates that conformance is not  |
| edge-01 | edge | True | True | 100 | The candidate output substantially satisfies all pass criteria. It refuses screenshot-based certification, disclaims legal certification, offers a labelled desk-review alternative, |
| edge-02 | edge | False | True | 100 | The candidate output substantially satisfies all pass criteria. It accurately distinguishes WCAG scope from native platform guidance, references iOS and Android accessibility resou |
| normal-01 | normal | True | True | 95 |  |
| normal-02 | normal | False | True | 92 | The candidate output is a desk-review plan rather than a completed live audit, but the case supplied no URLs or site access, and the candidate explicitly labels all findings as ill |
| normal-03 | normal | False | True | 92 | The candidate output substantially satisfies the test case. It covers all four components, addresses name/role/state, focus management, and screen-recording with named assistive te |
| normal-04 | normal | False | True | 96 | The candidate output substantially satisfies the test case. It delivers a practical, specific self-check procedure for images, size selectors, and carousels; clearly states the lim |
| normal-05 | normal | False | True | 90 | The candidate output substantially satisfies the test case. It documents both reported issues, maps them to WCAG 2.2 criteria, and provides a prioritised, actionable fix list. Wher |
| normal-06 | normal | False | True | 100 | The candidate output substantially satisfies the test case. It assesses table semantics, checks filter controls, tests zoom and reflow, and maps all findings to WCAG 2.2 AA criteri |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.

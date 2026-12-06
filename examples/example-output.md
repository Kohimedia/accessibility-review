# Example

```
## Scope & Method       [pages, tasks, devices, AT, target level]
## Barriers             [# | barrier | WCAG 2.2 criterion | severity | evidence | fix]
## Task Results         [task, keyboard, screen reader, zoom]
## Not Tested           [what and why]
## Prioritised Fix List [impact x effort]
## Conformance Note     [observations only; not a legal certification]
```

Worked example (fictional): **PasarGo**, a fictional Malaysian grocery-delivery site, reviewed on checkout and account flows against WCAG 2.2 AA.

| # | Barrier | Criterion | Severity | Evidence | Fix |
|---|---|---|---|---|---|
| 1 | Quantity buttons have no accessible name | 4.1.2 Name, Role, Value | High | Reader says "button" | Add labels |
| 2 | Errors not linked to fields | 3.3.1 Error Identification | High | Visual only | Programmatic link |
| 3 | Low-contrast helper text | 1.4.3 Contrast | Medium | Ratio below AA | Raise contrast |
| 4 | Page does not reflow at narrow width | 1.4.10 Reflow | High | Narrow viewport test | Responsive reflow |

This is illustrative for a fictional business. It is a technical review, not a legal certification.

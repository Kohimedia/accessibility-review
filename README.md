# Accessibility Review

WCAG 2.2 based accessibility review that lists prioritised barriers with success criteria, evidence, and remediation for Malaysian teams.

## What it does

Many Malaysian sites exclude people without meaning to: low-contrast text, mouse-only forms, images lost to screen readers, and menus that trap a keyboard. This skill performs a **WCAG 2.2 based review** of defined pages or templates and produces a prioritised list of barriers with the exact success criterion, evidence, and remediation.

## When to use

**Use when:**
- A site needs a WCAG 2.2 review before launch or procurement.
- Users report difficulty with forms, navigation, or reading.
- A redesign or component library must be checked.
- A tender asks for an assessment.

**Do not use when:**
- The request is a legal compliance certificate. Refuse.
- An overlay is claimed to make the site compliant. Refuse.
- The task is general UX. Use `website-audit`.
- The task is crawlability. Use `technical-seo-audit`.
- The task is performance. Use `web-performance-review`.

Trigger phrases: "accessibility audit", "WCAG check", "is our site accessible", "screen reader problems", "accessibility for our tender".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/accessibility-review` | `.claude/skills/accessibility-review` |
| OpenAI Codex | `~/.agents/skills/accessibility-review` | `.agents/skills/accessibility-review` |
| OpenCode | `~/.config/opencode/skills/accessibility-review` | `.opencode/skills/accessibility-review` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/accessibility-review.git ~/.claude/skills/accessibility-review
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/accessibility-review.git ~/.agents/skills/accessibility-review
```

Older Codex builds read `~/.codex/skills/accessibility-review` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/accessibility-review.git ~/.config/opencode/skills/accessibility-review
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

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

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 96.5) on 2026-12-06.

## Regional notes

Malaysia-first. Test on a mid-range Android phone; a mobile-heavy audience and small screens expose contrast, target-size, and reflow problems early. Check BM and English pages, since translated strings change layout. Local checkouts use FPX, cards, or e-wallets; verify payment by keyboard and screen reader, and never use real card or identity data.

The review references **WCAG 2.2** and is explicitly **not a legal certification** or legal advice; Malaysian law and procurement obligations need qualified advisers. Assess against AA unless specified. Route slow-page concerns to `web-performance-review`. Minimise and redact data.WCAG 2.2 applies to web content and web views. Native apps follow platform guidance (Apple Human Interface Guidelines, Android accessibility guidance); do not claim WCAG conformance for a native app. For embedded web views, apply WCAG and label the native shell separately.

**Portability notes (SEA):** WCAG is international, but legal obligations and assistive technology differ by country. Keep the method; re-check local law.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).

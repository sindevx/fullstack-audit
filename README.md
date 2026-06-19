# fullstack-audit

A **Claude Code skill** that runs a read-only, full-stack architecture audit of a
codebase — evaluating it the way a **CTO** and a **Product Manager** would — then
produces a calibrated viability verdict and a tiered scaling roadmap.

It reads, analyzes, and reports. **It never edits your files.**

## What it audits

Six pillars, each finding tagged `[Severity · Effort]` with `file:line` evidence
and a runnable experiment:

- **Backend / Infrastructure** — concurrency, pooling, transactions, N+1, indexes, error handling
- **API & System Design** — response-contract consistency, status codes, versioning, idempotency, service boundaries
- **Security / Data Protection** — authz on every route, injection, secrets, CSRF/XSS, rate limiting, PII/PHI
- **Frontend / Performance** — bundle size, render cost, state efficiency, hydration
- **UI/UX** — friction, accessibility (WCAG 2.2), cognitive load, error states
- **Design System** — tokens, component reuse vs. duplication, variant consistency, theming, adoption

It then forms a **viability hypothesis** (`viable` / `fragile` / `over-engineered`,
bound to concrete signposts) and a **3-tier roadmap** (Stabilize → Scale → Mature).

## Three ways to use it (one command)

```
/fullstack-audit                       # full audit — the pre-launch / milestone gate
/fullstack-audit the auth module       # scoped — audit just one subsystem
/fullstack-audit my branch changes     # diff — audit only what changed (everyday dev mode)
```

## When NOT to use it

- **Line-level bug hunting** → use a code-review tool; this works at the architecture level.
- **Greenfield design** → it audits code that *exists*; it can't ground an audit on a system not built yet.
- **Implementing fixes** → it recommends and maps fixes to roadmap tiers, but stays read-only by design.

## Install

```bash
git clone git@github.com:sindevx/fullstack-audit.git ~/.claude/skills/fullstack-audit
```

Then in Claude Code, run `/fullstack-audit` (or just ask "is this ready for
production?"). The skill works on any project you point it at.

## Layout

```
SKILL.md           # the skill (frontmatter + instructions)
evals/evals.json   # sample test prompts
```

## License

MIT — see [LICENSE](LICENSE).

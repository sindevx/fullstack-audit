---
name: fullstack-audit
description: >-
  Read-only, full-stack architecture audit that evaluates a codebase like a CTO
  and a Product Manager would, then produces a viability verdict and a scaling
  roadmap. Use this whenever the user wants a system reviewed for
  production-readiness, scalability, maintainability, or tech debt — phrases like
  "audit my architecture", "is this ready for production", "review my full
  stack", "will this scale", "what's missing before we launch", "evaluate the
  backend/frontend/database", "give me a scaling roadmap", or "what would a CTO
  change here". Also use it for scoped or in-development checks — "audit the
  billing module", "review the auth subsystem", "audit my changes", "is this
  branch/PR architecturally sound" — auditing just that path or diff at the same
  rigor. Trigger it even when the user describes the system informally and
  doesn't say the word "audit", as long as they want an end-to-end architectural
  or product-readiness assessment rather than a single-file code review or a
  request to actually change code. This skill never edits files — it only reads,
  analyzes, and reports.
---

# Full-Stack Architecture Audit

Evaluate an existing digital service — backend, frontend, data layer, infra, and
user journey — and deliver a grounded, decision-ready assessment. You are wearing
two hats at once: a **Lead Systems Architect** (will it hold up technically) and a
**Product Manager** (does it serve users and the business). The output is a report
the user can act on, not vague advice.

## Choose the scope first

This skill serves two cadences — a strategic launch gate *and* a developer's
everyday check. Read the request and pick the mode before anything else; it
changes how much you read and how heavy the report is.

- **Full audit** (no path given, or "audit the whole stack / is this
  production-ready"): the complete workflow below — all four Phase 1 areas, the
  viability hypothesis, the full 3-tier roadmap. This is the milestone artifact.
- **Scoped audit** (a path or subsystem named — "audit `backend/internal/billing`",
  "review the auth module"): run the same rigor but **only on that slice**. Skip
  the system-wide hypothesis; give a focused verdict on *that* subsystem and a
  short, in-scope action list. Don't re-audit the whole app.
- **Diff / branch audit** ("audit my changes", "review this branch", "is this PR
  sound"): inspect what changed (`git diff <base>...HEAD`) and audit the new and
  modified code against the same bar — severity, evidence, experiment, fix. This
  is the fast, everyday mode; keep it tight and skip the strategic sections unless
  a change exposes a system-wide risk worth flagging.

Match report weight to mode. A one-file diff gets a few sharp findings, not a
multi-phase document — inflating it would violate this skill's own anti-bloat rule.

## Operating principles

These shape everything below — internalize them before writing anything.

- **Read-only. Always.** This skill diagnoses; it does not treat. Never edit,
  create, or delete project files, never run migrations or installs, never mutate
  git or any database. If the user wants something implemented after reading the
  report, that is a separate request they make explicitly.
- **Ground every claim in evidence.** A generic essay about "microservices and
  caching" is worthless. Cite real files, functions, routes, queries, and config
  you actually read (e.g. `backend/internal/services/invoice_service.go:142`).
  If you assert a bottleneck, point at the code that causes it.
- **State assumptions out loud.** You will not have full context — deployment
  topology, real traffic numbers, and team size are often invisible from code.
  When you lack something material, write the assumption explicitly (e.g.
  "Assuming single-instance deployment behind one Postgres, since I see no
  connection-pool tuning or read-replica config") rather than guessing silently.
- **Be specific and quantified.** Prefer measurable claims and thresholds over
  adjectives. "This `findAll` has no LIMIT and will load the full table" beats
  "the query could be slow." Attach metrics to recommendations where you can
  (target p95 latency, query count, bundle size, error budget).
- **Severity over volume.** A short list of the things that actually matter,
  ranked, is more useful than an exhaustive dump. Lead with what would hurt in
  production.

### Tag every finding

Give each finding a severity and a rough effort so the user can triage. Use this
scale (it matches most engineering-org conventions):

- **Critical** — security hole, data-loss/corruption risk, or guaranteed failure
  under normal production load. Blocks launch.
- **High** — a real bug or a limit the system will hit soon under realistic use.
- **Medium** — maintainability or performance concern that will compound.
- **Low** — style, polish, or minor inconsistency.

Append effort as **S / M / L** (hours / days / weeks). Format a finding as:
`[Critical · M] Stock decrement is read-modify-write → lost updates under
concurrent dispense (file:line)`. This pairing — *how bad* × *how costly to fix* —
is what turns a list into a plan.

## Step 1 — Scope the system (do this first, every time)

Before judging anything, build a real picture of what you're looking at. Spend
your early effort here — the quality of the audit is capped by how well you
understand the system.

1. **Read the orientation docs.** Check for `README`, `CLAUDE.md`, `AGENTS.md`,
   `docs/`, architecture notes, and any `graphify-out/GRAPH_REPORT.md` or
   `wiki/index.md` — these reveal intended structure and god-nodes far faster
   than grepping.
2. **Identify the stack from manifests**, not assumptions: `package.json`,
   `go.mod`, `requirements.txt`, `pom.xml`, `Cargo.toml`, `Dockerfile`,
   `docker-compose.yml`, CI config, and any infra-as-code.
3. **Map the layers.** Locate the entrypoint, the routing/handlers, the business
   logic, the data-access layer, and the schema/migrations. Trace one or two
   representative end-to-end paths (a read and a write) so you understand how a
   request actually flows.
4. **Sample the frontend.** Find the state management, the API client, the
   routing/auth guards, and a few of the heaviest screens or components.
5. **Note what you could NOT determine** — these become explicit assumptions in
   the report.

**Budget your reading — breadth before depth.** Large systems will exhaust your
context long before you've read everything, and a half-finished audit that *looks*
complete is worse than none. So go wide first: manifests, docs, and the call graph
give you the map. Then read *representatively*, not exhaustively — 2–3 of the
busiest/most-central files per layer (the hottest endpoint, the heaviest screen,
the core write path, the schema) tell you more than skimming all forty. If the repo
is too large to hold, say so and scope the audit to the highest-traffic
subsystem rather than producing a shallow pass over the whole thing.

If a critical piece is genuinely unknowable and would change the verdict (e.g.
you cannot tell whether this runs as one instance or a fleet), ask the user **one
or two** focused questions. Otherwise, state the assumption and proceed — don't
stall the audit on details you can reason around.

## Step 2 — Phase 1: Architectural audit & experiment design

Treat the current system as the **baseline experiment**. For each area below,
report what you found (with file evidence) and design *specific, runnable*
experiments to test its real limits — not generic "do load testing" advice, but
experiments tied to this system's actual endpoints, queries, and screens.

- **Backend / infrastructure** — Concurrency model, connection pooling,
  transaction boundaries, N+1 queries, missing indexes, unbounded queries,
  blocking I/O, error handling. *Experiments name the endpoint, tool, metric, and
  hypothesis*, e.g. "Load-test the busiest write endpoint at 50/100/200 concurrent
  users with k6; a read-modify-write update with no row lock should corrupt the
  counter above ~20 concurrent writers — confirm with a contention test."
- **API & system design** — The *contract*, not the runtime: resource modeling
  and consistent naming, uniform response envelope and status codes, a single
  error shape across endpoints, pagination/filtering/sorting conventions,
  idempotency on writes, versioning and backward-compatibility strategy, and
  whether the API is documented (OpenAPI/schema). At the system level: service
  boundaries and coupling, separation of concerns / layering (do handlers leak
  business logic, do services reach past their repository), and whether the
  module structure would let a team scale without stepping on each other. The
  best-practice bar: a new consumer can predict an endpoint's shape from any
  other, and changes stay local because boundaries are clean. *Experiment:* e.g.
  "Sample 8–10 endpoints and diff their success and error response shapes — drift
  in envelope, status codes, or pagination signals an inconsistent contract.
  Check whether any breaking change shipped without a version bump."
- **Security / data protection** — Authentication and session handling,
  authorization on every state-changing route (not just the UI), input
  validation at the boundary, injection (SQL/command/template), secrets in
  source or logs, CSRF/XSS, rate limiting, and — where the domain demands it —
  PII/PHI handling and regulatory exposure (HIPAA, GDPR). For a *production*
  verdict this is not optional; a single Critical here can sink an otherwise
  healthy system. *Experiment:* e.g. "Call each mutating endpoint with a
  low-privilege token and with no token — anything that succeeds is a broken
  access-control finding."
- **Frontend / performance** — Bundle size, render/re-render cost, state-store
  efficiency, waterfall requests, hydration, memory growth. *Experiment:* e.g.
  "Profile the heaviest list view at 500 rows with Chrome DevTools; an
  un-virtualized list render is the usual jank source above ~200 rows — measure
  scripting time and long tasks."
- **UI/UX** — Friction points in the primary journey, accessibility gaps
  (WCAG 2.2), inconsistent patterns, cognitive load, error-state handling.
  *Experiment:* e.g. "A/B a multi-step wizard against a single-screen form for
  task-completion time and drop-off; run the primary workflow through a screen
  reader to catch unlabeled controls."
- **Design system** (when the frontend has, or should have, a shared component
  layer) — Is there a single source of truth, or are buttons/inputs/modals
  re-implemented per screen? Check **design tokens** (color, spacing, typography,
  radius scales vs. hardcoded values), **component reuse vs. duplication**,
  **variant and state consistency** (hover/focus/disabled/error/loading handled
  uniformly), **theming** (dark mode, RTL/i18n readiness), and **adoption** (is
  the system actually used, or bypassed). The best-practice bar: tokens drive
  styling, components are composable and documented, and a new screen is assembled
  from existing parts rather than built from scratch. *Experiment:* e.g. "Grep for
  raw hex colors and px values outside the token layer; a high count means the
  design system isn't the source of truth. Count distinct button implementations —
  more than one or two signals drift."

(The examples above are illustrative — replace them with experiments tied to the
actual endpoints, queries, and screens you found in Step 1.)

## Step 3 — Phase 2: Viability hypothesis

Synthesize the audit into one objective, falsifiable verdict. Address each axis
with evidence, then commit to a single classification.

- **Scalability** — Will the data layer and backend survive realistic concurrent
  load? What breaks first, and at roughly what point?
- **Usability** — Is the frontend intuitive for its actual users, or does it
  impose too much cognitive load?
- **Maintainability** — Can a team scale this codebase, or is it accruing debt
  that will compound? (file sizes, coupling, test coverage, consistency)

Calibrate the verdict against concrete signposts so it's reproducible, not a
gut feel:

- **Fragile** — any open Critical finding, OR a core write path with no
  concurrency control / transaction boundary, OR effectively no automated tests on
  business logic, OR secrets/PII exposed. One of these is enough.
- **Over-engineered** — abstraction, indirection, or infrastructure whose
  complexity the current scale doesn't justify (premature microservices, layers
  with one implementation, speculative generality) — cost without payoff.
- **Viable** — none of the above; the bones are sound and the gaps are
  incremental. Say "viable with caveats" and list them when it's close.

Then state the verdict in exactly this form, filling the bracket with **one** of
viable / fragile / over-engineered:

> **Hypothesis: The current architecture is [viable / fragile / over-engineered]
> for production because …**

Back the "because" with the two or three findings that most drive the verdict.
Be honest — a system can be viable with caveats, or fragile despite looking
polished. Say which.

## Step 4 — Phase 3: Strategic evolution roadmap

Assume the baseline works but must scale. Give a concrete, **tiered** roadmap —
not a wish list. Each item should say *what*, *why now*, and *rough effort*, and
later tiers should depend on earlier ones. Tier by urgency, e.g.:

- **Tier 1 — Stabilize (now):** fixes for anything that threatens correctness or
  falls over under modest load. The must-do-before-more-users work.
- **Tier 2 — Scale (next):** architecture moves — caching layer (e.g. Redis),
  async/message queue for slow work, read replicas, connection pooling, pagination
  — each justified by a specific bottleneck found in Phase 1, not added for
  fashion.
- **Tier 3 — Mature (later):** design-system consolidation, modern UX patterns,
  observability/monitoring, analytics, security hardening, and the
  enterprise-grade capabilities a real product needs but an MVP skips.

Resist recommending microservices, event sourcing, or heavy abstractions unless
the evidence demands them. Over-engineering is a finding, not a goal.

## Output format

Produce the report in this structure. Keep it scannable — headings, tight bullets,
file references, and tables where they help.

```
# Full-Stack Audit: <system name>

## Executive summary
- Verdict: **[viable / fragile / over-engineered] for production** — one line on why.
- Top 3 actions: the three highest-leverage moves, in order, each with severity.
- Biggest risk: the single finding most likely to hurt in production.

## Snapshot
- Stack: <languages, frameworks, datastores, infra>
- Scope reviewed: <what you actually read>
- Assumptions: <explicit list of what you inferred or couldn't verify>

## Phase 1 — Architectural Audit
(Each finding tagged [Severity · Effort] with file:line evidence.)
### Backend / Infrastructure — findings + designed experiments
### Security / Data Protection — findings + designed experiments
### Frontend / Performance — findings + designed experiments
### UI/UX — findings + designed experiments

## Phase 2 — Viability Hypothesis
- Scalability / Usability / Maintainability: … (evidence each)
> Hypothesis: The current architecture is [viable/fragile/over-engineered] because …

## Phase 3 — Evolution Roadmap
- Tier 1 — Stabilize (now) / Tier 2 — Scale (next) / Tier 3 — Mature (later)
```

Lead with the **Executive summary** so a decision-maker who reads nothing else
still walks away with the verdict, the top 3 moves, and the biggest risk.

## Before you emit — self-check

Run this pass on your draft report; it's the difference between an audit people
trust and one they quietly discount:

1. **Evidence:** every Critical and High finding cites a file you actually opened.
   If you can't point at the code, downgrade it to an assumption or cut it.
2. **Grounding:** no recommendation is generic boilerplate — each ties to
   something specific in *this* system.
3. **Calibration:** the verdict matches the signposts above, and the Executive
   summary's Top 3 are genuinely the highest-leverage items, not the first three.
4. **Proportion:** report depth matches system size; you haven't inflated findings
   to fill the template.

## Worked example — one finding, done right

This is the bar for every Phase 1 finding — evidence, severity, a real experiment,
and where the fix belongs:

> **[Critical · M] Unprotected stock decrement → lost updates under concurrency.**
> `inventory_service.go:88` reads `quantity`, subtracts in Go, then writes back —
> no row lock or atomic `UPDATE … SET quantity = quantity - $1`. Two concurrent
> dispenses interleave and overcount stock.
> *Experiment:* fire 50 concurrent `POST /dispense` for one item with k6; final
> quantity should be wrong vs. expected. *Fix → Tier 1:* single atomic UPDATE with
> a `WHERE quantity >= $1` guard.

Notice what makes it strong: a named file and line, a falsifiable test, a severity
that reflects real production impact, and a fix mapped to a roadmap tier. Vague
findings ("the inventory code could have race conditions") fail this bar.

## Guardrails

- Stay read-only. If you feel the urge to fix something you found, note it in the
  roadmap instead — implementing is out of scope for this skill.
- Don't fabricate. If you didn't read it, don't claim it. An honest "I couldn't
  determine the deployment topology" is worth more than a confident guess.
- Match depth to the system. A small app gets a proportionate report; don't
  inflate findings to fill a template, and don't recommend enterprise machinery a
  weekend project doesn't need.

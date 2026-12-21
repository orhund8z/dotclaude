# Squad — design rationale

This document explains **why** Squad works the way it does. It is not a spec: the behaviour is
defined by [`skills/squad/SKILL.md`](../skills/squad/SKILL.md), its
[`references/`](../skills/squad/references/), and the persona files in [`agents/`](../agents/).
Change those; update this file only when a decision below changes.

The original idea, as first written, is kept in [`original-prompt.txt`](./original-prompt.txt).

## Goals

1. **Build the right thing** — validate direction with working software before investing in it.
2. **Progress with caution** — the user sees the outcome at each milestone and approves it.
3. **Finish fast and cheaply** — no wasted tokens, no rework from late feedback.
4. **Safe by default** — reviewed, tested, least-privilege, rollback points, no irreversible
   actions without approval.

## Decisions

### D1 — Incremental delivery with a proof of concept first (2.0.0)

**Problem.** Version 1.x ran Analyze → Plan → Dev → Review as one big batch after a single plan
approval. The first working software appeared at the very end, so a wrong direction was discovered
after it had been fully built, tested, and reviewed — the most expensive point to learn it.

**Decision.** Shape → **PoC** → **Increments** → Harden. The PoC is a *walking skeleton*: the
thinnest slice through every layer, runnable with one command. Increments are independently
demoable, ordered risk-first, and each ends at a gate.

**Why.** Standard practice in iterative delivery (walking skeleton, vertical slices, short feedback
loops): the cost of a change grows with how much is built on top of the wrong assumption.

### D2 — Gates at milestones, no questions between them (2.0.0, refines 1.1.0; superseded by D10)

**Decision.** The user is asked only at kickoff (one batch) and at gates (Brief, PoC, each
increment). Between gates the orchestrator decides, logs the decision, and reports it at the next
gate. "Approve the rest" turns on autopilot.

**Why.** 1.1.0 removed mid-run questions but left one gate, which meant no visibility during the
build. Gates at milestones give control at the moments that matter without the interruption cost
of ad-hoc questions.

### D3 — Hybrid testing (2.0.0)

**Decision.** PoC: one smoke/acceptance check. Increments: tests written with the increment, TDD
for core domain logic. Harden: edge-case matrix, end-to-end, coverage bar, security.

**Alternatives.**
- *All tests at the end* — defects accumulate across increments and are expensive to localise; the
  final QA pass becomes a big-bang.
- *Full QA after every phase* — repeats cross-cutting work (edge-case matrices, coverage, security)
  on an incomplete system.

**Why.** Tests are cheapest while the code is fresh, but writing them before the direction is
validated wastes them. The PoC gate is the point where direction is validated, so TDD starts
right after it.

### D4 — Sonnet by default, model profiles tied to effort (2.0.0)

**Evidence.** A measured medium-effort run of 1.1.0 (small Python CLI, ~6.5 minutes, $3.50 total):

| Turn | Time | Cost | By model |
|---|---|---|---|
| Kickoff | 17 s | $0.40 | Opus $0.40 |
| Analyze + Plan (PM, Architect on Opus) | 197 s | $1.22 | Opus $1.22 |
| Dev + Review + fix round | 180 s | $1.88 | Opus $1.57 (orchestrator), Sonnet $0.31 |

Opus was ~91% of the cost; the actual building and reviewing on Sonnet cost $0.31. The orchestrator
alone read ~1M cached input tokens in the build turn.

**Decision.** Three profiles — Fast, Balanced (default), Deep — selected by effort and overridable.
Opus only in Deep, for PM, Architect, and CEO. The orchestrator recommends the session model
(`/model sonnet` or `/model opus`) at kickoff, since it can't switch its own.

**Measured on 2.0.0** (same task, medium effort, Balanced profile, sonnet session): kickoff →
Brief gate → PoC gate → inc-1 gate → "approve the rest" → inc-2 → Harden → final report.

| | 1.1.0 | 2.0.0 |
|---|---|---|
| Total cost | $3.50 (91% Opus) | $4.23, all Sonnet ($3.61 excluding one turn lost to a since-fixed background-agent issue) |
| User checkpoints | 2 (kickoff, plan) | 5 (kickoff, brief, PoC, inc-1, autopilot) |
| First working software | at the end | after the PoC (~3rd turn) |
| Tests at the end | 12 | 58, coverage 93/94 lines |
| Rollback points | none | one commit per milestone |

So the total spend is about the same, but it buys far more: earlier feedback, more gates, more
tests, rollback points. Each extra gate re-reads the orchestrator's conversation, which is why the
saving from Sonnet does not show up as a lower total; "approve the rest" is the lever for runs
where the user trusts the direction.

**Plus context discipline:** the orchestrator reads ≤ 200-word handoffs, not artifacts; personas
get paths, not pasted content; the Reviewer reviews only the increment's diff; the orchestrator no
longer re-runs checks the Reviewer already ran.

### D5 — Fewer cold starts at medium (2.0.0; the line-up is a separate knob since D11)

**Decision.** At medium effort a single Architect call writes scope, design, and roadmap. PM and
CEO run only at high effort (CEO also on request).

**Why.** Each subagent starts cold and re-reads the same context; two calls for a medium-sized job
doubled that cost without a matching gain. The CEO's value/ROI framing overlapped with the PM's.

### D6 — One local commit per milestone (2.0.0)

**Decision.** On a clean git tree, work on a local `squad/<slug>` branch and commit once per
approved milestone. Never push.

**Why.** Every gate gets a rollback point, and the Reviewer gets a precise diff to review.

### D7 — Least privilege, honestly stated (2.0.0)

Reviewer and SecOps now have `Write` for their reports (1.x told them to write reports but gave
them no `Write`, so they used `Bash`). Any persona with `Bash` can technically modify files, so
"reviewers never edit source" is enforced by instructions; the docs say so explicitly instead of
implying a tool-level guarantee.

### D8 — The skill is tested like code (2.0.0)

- Behavioural evals in [`evals/`](../evals/) for `claude plugin eval`: one kickoff batch, no code
  before the Brief gate, explicit model/effort on every persona call, a roadmap that starts with a
  PoC.
- CI validates the plugin and marketplace manifests, agent frontmatter, and doc links.
- Semantic versioning in `plugin.json`, history in [`CHANGELOG.md`](../CHANGELOG.md).
- A single source of truth: the old 375-line `prompts/squad.md` spec, which had to be kept in sync
  by hand, is replaced by this rationale document.

### D9 — Orchestrator call budget (2.1.0)

**Problem.** In the 2.0.0 run ~87% of all tokens read were the orchestrator re-reading its own
conversation: every tool call it makes re-sends the skill, the history, and all tool output
(~80K tokens by mid-run). A one-line `sed` on `STATE.md` cost as much as a persona call.

**Decision.** The orchestrator's own calls are budgeted per step: one call per persona that runs,
plus one combined branch/commit call per milestone. Personas keep `STATE.md` current (the
orchestrator names the update in their prompt); gate messages come from handoffs, not artifact
reads; the orchestrator never re-runs a check a persona already ran.

**Result.** Orchestrator calls 30 → 17, tokens re-read 2.52M → 1.18M, total cost $3.62 → $2.97
on the same task (one fewer increment this time, so the per-call figures are the fair measure).

### D10 — Run through by default; the user picks the stop points (2.2.0, refines D2)

**Problem.** D2 put a gate at every milestone. That gives control, but every gate is a turn the
user must take and a re-read of the orchestrator's growing context, and it didn't fit "just build
it and show me the code". Pausing also had no defined way back in.

**Decision.** One kickoff question picks the stop points (`brief`, `poc`, `each-increment`,
`build-complete`); default none. Everything else runs through. Any stop can **park** the run
(`Phase: parked at …` + a commit), and "resume the squad" returns to the same stop from
`STATE.md`, in the same session or a new one.

**Why.** The user decides the trade-off between supervision and speed per run, once. Stops cost
nothing when not chosen, and parking turns `STATE.md` from a log into an actual resume point.

### D11 — Effort, team, and profile are independent (2.3.0, refines D5)

**Problem.** D5 tied the persona line-up to effort: CEO and PM ran only at `high`. Users wanted the
full SDLC company (CEO, PM, Architect, SecOps) at medium depth and on cheaper models.

**Decision.** Three orthogonal knobs: **effort** (how deep: increments, tests, docs), **team**
(`lean` or `full`: who runs), **profile** (which models). Every profile defines all six personas.
Effort preselects the usual team and profile; any combination is allowed.

**Why.** Each knob answers a different question — how thorough, how many perspectives, how much
model per perspective — and coupling them forced users to over-buy one to get another.

### D12 — Cost is reported from the run's own figures (2.4.0)

**Problem.** Users want to know what a run cost: tokens, input and output, models, duration, dollars.
The run can see only subagent `<usage>` totals; the orchestrator's own spend is invisible to it, and
a $ figure needs prices that change.

**Decision.** Record each subagent's usage in `STATE.md` at the commit call the run already makes,
write the final report once with the totals, estimate $ from a pricing reference with a stated
blend, label it as an estimate, and point to `/cost` for the exact total. No extra calls.

**Why.** Honest numbers the run can measure beat precise-looking ones it can't; piggybacking on
existing calls keeps the cost of tracking near zero.

### D13 — Writing style follows what the reader does (2.5.0)

**Problem.** Run instructions and decision records need to be unambiguous to a reader without the
run's context. ASD-STE100 style helps there, but its sentence limits break up reasoning.

**Decision.** Choose per section, not per file. Text the reader follows or looks up uses ASD-STE100
style; text the reader evaluates uses plain prose with no word limit. Defined once in
`references/artifacts.md`; the orchestrator passes it to each persona. Not a review gate.

**Why.** STE on everything risks dropped conditions in threat models and trade-offs. A misapplied
style on a README step is cheap; a lost condition on a risk is not.

### D14 — The Designer is an optional add-on, off by default (2.6.0, extends D11)

**Problem.** The six personas cover scope, system design, code, review and security, but nobody owns
the user experience. On a UI-heavy build the Developer improvises each screen, and the Architect
designs components and data flow, not flows and states. Making a designer part of every run would
add a Shape call and a handoff to backend and CLI work that has no UI.

**Decision.** A seventh persona, `squad-designer`, behind a switch that is independent of effort,
team and profile and off by default. For small UI the Architect and Developer decide. The switch is
recommended at kickoff only when the request is UI-heavy, accepted when the user asks, and
addable at any stop point (Designer `reshape`, then Architect `reshape`). It runs in Shape before the
Architect, because the roadmap must slice UI work along its flows; run in parallel, the Architect
would cut the roadmap blind. It writes `design.md` with `UX-n` requirements that the Developer
builds to and the Reviewer checks.

**Why.** The extra handoff pays off only when the experience is a large part of the product. A
separate switch keeps the cost with the projects that need it. The strongest counter-argument is
drift: `design.md` is one more document that can fall out of step with the code. The `UX-n` IDs and
the Reviewer's design-conformance check are the guard; a lean run without a designer is unchanged.

### D15 — Ground the Designer in a verified reference, not in memory (2.7.0, extends D14)

**Problem.** A stack-agnostic Designer cannot say "use this library", so the build falls back to
whatever the Developer knows. Asking a model to "find the best UI repositories" at run time invites
stale or invented answers, and it can copy a library that is archived or unmaintained.

**Decision.** Keep a short, dated reference (`references/ui-foundations.md`) of options whose facts
were checked against the GitHub API, with a rule to choose by existing stack, accessibility,
maintenance, scope and code ownership. The Designer re-verifies each pick live and records what it
checked. The result is a recommendation; the Architect decides. Third-party agent skills in the list
are inspiration only and are never installed or run.

**Why.** A curated, verified list gives the benefit of "best repositories" without trusting a
star count or a model's memory. The strongest counter-argument is rot: the list ages. The date on
the file, the six-month re-check rule and the live verification step are the guard. Open choice
stays possible: the reference says a plain-HTML answer is valid, so the list does not push a
library into every UI.

## Review scorecard (2.0.0 review)

| Area | 1.1.0 | 2.0.0 target |
|---|---|---|
| Incremental delivery (PoC, milestones) | 3 | 9 |
| Feedback loop & gates | 5 | 9 |
| Testing / QA strategy | 5 | 8.5 |
| Cost & speed | 4 | 8 |
| Role design & least privilege | 6 | 8.5 |
| Model configuration | 7 | 9 |
| State, traceability, rollback | 7 | 8.5 |
| Skill engineering (evals, CI, versioning) | 2 | 8 |
| Docs & diagrams | 7 | 8.5 |
| **Overall (weighted)** | **5.4** | **≈ 8.7** |

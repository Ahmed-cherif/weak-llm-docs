# Documentation kit for a weak LLM — build a governed multi-agent app without guessing

**Markdown only. 28 files. No code.** These are the documents that make a limited-context model
succeed on a task it would otherwise fumble: fixed steps, exact commands, expected output, stop
conditions, and the invariants it must never trade away.

The full build book is included as `MASTER-BUILD-BOOK.md` (4.6 MB, 48 parts) — but **never open it
whole**: a limited-context model that reads 4.6 MB learns nothing and forgets the steps. Open it by
section only, when `docs/agent-build/INDEX.md` sends you there (§5 gate · §6 fleet · §7 gateway ·
§8 approvals · §13 security · §42 evidence · §46 any use case · §47 domain playbooks · §48 the skill).

The code these documents describe lives in `github.com/Ahmed-cherif/copilot-kit`
(`examples/sentinel-app/` — 26 tests, `examples/travelops-min/` — 103 tests). Clone it when a step tells
you to run something.

## Why documents instead of prompts

A weak model fails in four predictable ways:

| Failure | The document that prevents it |
|---|---|
| invents an API that does not exist | `docs/BUILD-GUIDE.md` §2 — verified signatures only |
| changes three files to fix one line | `START-HERE.md` §1 — one file per turn, minimal diff |
| says "done" without running anything | `VERIFY.md` — the command and the expected string for every step |
| quietly weakens a control to make a test pass | `docs/agent-build/invariants.md` — seven invariants, each with its test, plus the stop rule |

## Read in this order

| # | File | What it gives you |
|---|---|---|
| 1 | `START-HERE.md` | the twelve build steps, the rules of engagement, the stop conditions |
| 2 | `VERIFY.md` | command → expected output → fix, for every layer; the failure table |
| 3 | `docs/BUILD-GUIDE.md` | the operating manual: architecture in one paragraph, verifiable API signatures, file-by-file map |
| 4 | `docs/agent-build/invariants.md` | the seven invariants with the failure story and the test that proves each |
| 5 | `docs/agent-build/code-map.md` | module → responsibility → what it may not do |
| 6 | `.github/copilot-instructions.md` | always-on rules for the agent (gate ladder, must/must-not, definition of done) |
| 7 | `.github/instructions/*.instructions.md` | path-scoped rules, auto-applied when you edit that layer |
| 8 | `.github/prompts/*.prompt.md` | reusable tasks: new domain, gate, review, security corpus |
| 9 | `.github/chatmodes/*.chatmode.md` | architect and reviewer personas |
| 10 | `docs/agent-build/instantiation.md` · `domain-playbooks.md` | a new enterprise case in ten steps; eight ready domain recipes |
| 11 | `docs/agent-build/operations.md` · `enterprise-answers.md` | SLO/DR/runbooks; the fifteen questions buyers and reviewers ask |
| 12 | `SKILL.md` | the same knowledge as a portable Agent Skill (Claude, pi, other agents) |
| 13 | `MASTER-BUILD-BOOK.md` | the deep reference, **by section only** — code, schema, migrations, policy packs, proofs (4.6 MB, 48 parts) |

## How to drive a weak model with these files

```text
1. Give it START-HERE.md and the one file from the twelve steps it must change.
2. Ask for the step's verification command output before anything else.
3. If it reports a failure, paste VERIFY.md §4 (failure → cause → fix) and let it fix one cause.
4. Refuse any answer that does not contain a command and its output.
5. When it wants to change a second file to make one step pass: stop. That is a design smell,
   not a fix — ask which invariant is at risk.
```

In VS Code with Copilot, the four files under `.github/` load automatically; type
`/new-domain`, `/gate-verdict`, `/review-agent-app` or `/security-corpus` to run a task.

## The seven invariants (the reason this kit exists)

1. No slot without an evidence span — a value survives only if quoted from the source.
2. Deterministic facts are computed, never generated (rates, limits, eligibility, SLA).
3. Nothing executes before the gate accepts or discloses defaults.
4. Every tool call is schema-pinned, policy-checked, budgeted.
5. Approval is durable state, never a UI modal.
6. Cost and CO₂ are measured per request.
7. Failure directions are chosen and fail-closed (policy engine down ⇒ deny).

A weak model will try to satisfy a failing test by relaxing one of these. The documents make that
failure visible instead of silent.

## Boundaries

Not included, deliberately: source code, the 57-chapter narrative book, PDFs, diagrams. A limited-context model drowns in them; the twelve steps do not need them. When a step
requires the deep reference, `docs/agent-build/INDEX.md` names the exact section of the book to open.

## Licence

MIT — see the reference repository.

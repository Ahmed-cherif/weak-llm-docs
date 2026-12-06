# Copilot instructions — documentation kit for a weak model

This repository contains **only Markdown**: the operating instructions, the invariants, the twelve
build steps, the verification commands and the domain playbooks. **No code is shipped here on purpose** —
the working code lives in the reference repository
(`github.com/Ahmed-cherif/copilot-kit`, folders `examples/sentinel-app/` and `examples/travelops-min/`).

Read in this order, and stop as soon as you have what you need:

1. `START-HERE.md` — the twelve steps and the rules of engagement.
2. `VERIFY.md` — the exact command, the expected string, and the fix when it fails.
3. `docs/BUILD-GUIDE.md` — the operating manual for the code: verified API signatures, file by file.
4. `docs/agent-build/invariants.md` — the seven invariants and the test that proves each one.
5. `docs/agent-build/code-map.md` — which module owns what, and what each module may not do.
6. `.github/instructions/*.instructions.md` — path-scoped rules, loaded automatically when you edit code.
7. `docs/agent-build/instantiation.md` + `domain-playbooks.md` — only when adding a new domain.

## How to behave when you are the weak model in the loop

- **One file per turn.** Open it, quote the function, change only that function.
- **Never invent an API.** If it is not in `docs/BUILD-GUIDE.md` §2 or in the file you opened, it does
  not exist. Say "not found".
- **Run the verification command after every change** and paste its output. No output ⇒ not done.
- **Do not refactor, rename, or add dependencies.** Keep diffs minimal and local.
- **Stop at the first failure.** Read the traceback bottom-up, fix one cause, re-run.
- **Prefer copying** the reference implementation's function over writing a new one.
- **Ask instead of assuming** when a value or a rule is missing from the docs.
- **Never put authorisation in a prompt.** Policy is code (`policy/*.rego`).
- **A number without a source is a bug.** Every value in a dossier cites the branch that produced it.

## The seven invariants (if a step would break one, stop and say so)

1. No slot without an evidence span — a value survives only if quoted from the source.
2. Deterministic facts are computed, never generated (rates, limits, eligibility, SLA).
3. Nothing executes before the gate accepts or discloses defaults.
4. Every tool call is schema-pinned, policy-checked, budgeted.
5. Approval is durable state, never a UI modal.
6. Cost and CO₂ are measured per request.
7. Failure directions are chosen and fail-closed (policy engine down ⇒ deny).

## Gate decision ladder (fixed order, first match wins)

```text
blocking finding → REJECT · policy deny → REJECT · rule blocking → ESCALATE
evidence failure → ESCALATE · contradiction → CLARIFY · risky content → ESCALATE
missing required slots → CLARIFY · completeness < 0.75 → CLARIFY · otherwise ACCEPT
```

## Definition of done for any answer you give

1. The command you ran, and its output, are in the reply.
2. The file(s) you changed are named, and nothing else was touched.
3. If a step cannot pass without weakening an invariant, you said so instead of coding around it.

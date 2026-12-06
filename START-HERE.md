# START HERE — build this with a weak model

You are an LLM with limited context. This repository is designed so that you can build the whole
system **one file at a time, verifying after every step**. Follow it literally; do not improvise.

If you only read one section, read **§1 Rules of engagement** and **§2 The twelve steps**.

---

## 0. What you are building (one paragraph)

A FastAPI service where an employee writes a request in prose ("from Tunis to Paris 10-12 Feb 2027
for the STEG meeting, CC-4410, max 2500 TND"). A **gate** checks it is complete and safe and returns
`accept | clarify | reject | escalate`. An accepted request runs in a **durable LangGraph session**
that fans out to specialist agents **in parallel**. Agents reach the outside world **only through an
MCP gateway** that asks **OPA** for permission, pins the tool schema, reserves budget and writes a
ledger row. A human **approves** with authority. The output is a **citable dossier**: every number is
one click from the branch that produced it. Admins read KPIs and can ask for charts in plain language.

Two working references are cited throughout — the code is **not** in this documentation kit; it lives in
the reference repository `github.com/Ahmed-cherif/copilot-kit`:

| Reference | Tests | What it is |
|---|---|---|
| `examples/sentinel-app/` | 26 | the full FastAPI app: gate, clarification, LangGraph fan-out, MCP gateway, OPA pack, text-to-SQL, KPIs, Redis limits, Postgres schema, Compose + K8s |
| `examples/travelops-min/` | 103 | the deterministic core: evidence rule, rules layer, guardrails, planner, synthesis, attack corpus, golden corpus |

`docs/BUILD-GUIDE.md` is the operating manual for that code — **read it before changing any file**.
If you do not have the repository checked out, ask for it; do not write code from memory.

---

## 1. Rules of engagement (non-negotiable for a weak model)

1. **One file per turn.** Open the file, quote the function you will change, change only that function.
   Never rewrite a file you have not opened in this session.
2. **Never invent an API.** If a function, table or field is not in the file or in
   `docs/BUILD-GUIDE.md`, it does not exist. Say "not found" instead of guessing.
3. **Run the test command after every change** and paste the output. A step is done only when the
   command prints the expected result in §2.
4. **Do not add dependencies.** The reference `requirements.txt` is complete.
5. **Do not refactor.** If a name is ugly, keep it. Renames break the guide and the tests.
6. **Stop at the first failure.** Read the traceback bottom-up, fix one cause, re-run. Do not change
   two things at once.
7. **Copy working code before writing new code.** If the reference implementation has the function,
   copy it exactly, then adapt.
8. **Ask instead of assuming.** If a step needs a value you do not have (tenant id, cost centre, rule
   threshold), write the step as a question and stop.
9. **Never put authorisation in a prompt.** Policy is code (`policy/*.rego`). If a request would need
   the model to decide permission, the design is wrong.
10. **A number without a source is a bug.** Every value in a dossier must carry the branch and the
    citation that produced it.

---

## 2. The twelve steps (each ends with a command that must pass)

Work in the reference repository's `examples/sentinel-app/` unless stated. After every step run the
command and compare with `VERIFY.md`.

| # | Goal | Files | Command | Expected |
|---|---|---|---|---|
| 1 | See the app run | — | `pip install -r requirements.txt && pytest -q` | `26 passed` |
| 2 | Understand the contract | `app/intake/contract.py` | `python -c "from app.intake.contract import REQUIRED_SLOTS; print(REQUIRED_SLOTS)"` | the 8 slot names |
| 3 | The gate decides | `app/intake/extractor.py`, `app/intake/gate.py` | `pytest -q tests/test_sentinel.py -k gate` | gate tests pass |
| 4 | Evidence rule | `app/intake/extractor.py` (`enforce_evidence`) | `pytest -q -k evidence` | slots without a quote disappear |
| 5 | Clarify once | `app/intake/clarify.py` | `pytest -q -k clarify` | one grouped question, ≤ 5 fields |
| 6 | Deterministic rules | `app/domain/` (or `app/travel/`) | `pytest -q -k rules` | same input twice → same numbers |
| 7 | Fan-out | `app/orchestrator/graph.py` | `pytest -q -k orchestrator` | 4 branches, failure is a value |
| 8 | Tool gateway | `app/gateway/mcp_gateway.py` | `pytest -q -k gateway` | unlisted tool refused, schema pinned |
| 9 | Policy | `policy/*.rego`, `app/gateway/opa.py` | `pytest -q -k opa` | deny by default, named reasons |
| 10 | SQL guard | `app/analytics/text_to_sql.py` | `pytest -q -k sql` | one statement, tenant-scoped, row-capped |
| 11 | Dossier + approvals | `app/orchestrator/`, `app/api/` | `pytest -q -k dossier` | every number cites a branch |
| 12 | The whole system | everything | `pytest -q` then the demo | `26 passed` and a coherent dossier |

Full commands, expected strings and failure fixes: `VERIFY.md`.

---

## 3. Where to look when you are stuck

| Symptom | Read this |
|---|---|
| "I do not know the signature" | `docs/BUILD-GUIDE.md` §2 *Verified API reference* — every signature there was checked against vendor docs |
| "Which file owns this?" | `docs/agent-build/code-map.md` — module → responsibility → allowed I/O |
| "What must never happen?" | `docs/agent-build/invariants.md` — seven invariants with the test that proves each |
| "The design is unclear" | `.github/copilot-instructions.md` — the gate ladder and the must/must-not list |
| "I need a new domain" | `docs/agent-build/instantiation.md` + `examples/travelops-min/domains/*.json` |
| "Tests fail and I do not know why" | `VERIFY.md` §4 *Failure → cause → fix* |
| "I need the deep book" | not shipped here on purpose — see `README.md` §4 |

---

## 4. Stop conditions

Stop and report instead of continuing when:

- a test that passed at step *n* fails at step *n+1* (you broke something — revert to the last passing state);
- a step needs a decision the guide does not make (tenant, currency, threshold);
- you are about to edit more than one file to make one step pass;
- you are about to add a dependency, a new table, or a new decision point;
- the only way to pass a test is to weaken an invariant. That is not a fix; say so.

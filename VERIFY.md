# VERIFY — the exact commands, the expected output, and the fix when it fails

Every command runs from the reference repository's `examples/sentinel-app/` unless stated otherwise.
That code is **not** in this kit (it is Markdown only) — check out `github.com/Ahmed-cherif/copilot-kit`
first. Copy the commands; do not retype them from memory.

## 0. One-time setup

```bash
cd path/to/copilot-kit/examples/sentinel-app
python -m venv .venv && . .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install pytest pytest-asyncio                    # pytest-asyncio is required by the async tests
```

Expected: `Successfully installed …` and no error. If `pip` fails, stop — you have a network or Python
version problem, not a code problem.

## 1. The suite

```bash
python -m pytest -q
```

Expected (last line): `26 passed`. If you see `1 failed, 25 passed` **with**
`async def functions are not natively supported`, you skipped `pytest-asyncio` in step 0.

The deterministic core ships separately:

```bash
cd ../travelops-min && python -m pytest -q
```

Expected: `103 passed`.

## 2. One layer at a time

| Layer | Command | Expected |
|---|---|---|
| Gate / intake | `python -m pytest -q -k intake` | 1 passed |
| Clarification | `python -m pytest -q -k clarify` | 3 passed |
| SQL guard | `python -m pytest -q -k guard` | 8 passed |
| PII masking | `python -m pytest -q -k mask` | 1 passed |
| Admin commands | `python -m pytest -q -k admin` | 1 passed |
| Rate limiting | `python -m pytest -q -k rate` | 1 passed |
| Travel rules | `python -m pytest -q -k "travel or mission or passport or budget or class or cost"` | 11 passed |
| Planner fan-out | `python -m pytest -q -k plan` | 1 passed |
| Evidence rule (core) | `cd ../travelops-min && python -m pytest -q -k evidence` | 5 passed |
| Guardrails | `cd ../travelops-min && python -m pytest -q -k guardrails` | 20 passed |
| Attack corpus + golden | `cd ../travelops-min && python -m pytest -q -k "corpus or golden" -s` | prints `containment_rate=100.00%` and `false_deny_rate=0.00%` |

## 3. The demo (end to end, no services needed)

```bash
cd ../travelops-min
python -m demo.run "from Tunis to Paris 10-12 Feb 2027 for the STEG meeting, CC-4410, max 2500 TND"
```

Expected, in this order: `decision: accept`, `completeness: 1.0`, `nights: 2`, a per-diem amount,
`visa_required: True`, an approval chain starting with `manager`, eight branches, a `cost_usd` figure
and `verify ok=True`.

With the full service (needs Postgres, Redis, OPA — see `README.md` §*Run it*):

```bash
docker compose -f deploy/docker-compose.yml up -d
psql "$DATABASE_URL" -f sql/schema.sql
opa run --server --addr 0.0.0.0:8181 policy/
uvicorn app.main:app --reload
curl -s localhost:8000/api/v1/requests -H 'content-type: application/json' \
  -d '{"text":"summarise last quarter revenue by country for the board pack","client_request_id":"demo-1"}'
```

## 4. Failure → cause → fix

| Message | Cause | Fix |
|---|---|---|
| `async def functions are not natively supported` | `pytest-asyncio` missing | `pip install pytest-asyncio` |
| `ModuleNotFoundError: app` | you ran pytest from the wrong directory | `cd path/to/copilot-kit/examples/sentinel-app` |
| `AssertionError` in a `-k clarify` test | two questions were asked instead of one grouped question | read `app/intake/clarify.py`, keep the single grouped path |
| `KeyError: 'tenant'` | tenant read from the body instead of the token | `app/platform/` auth dependency; never `payload["tenant"]` |
| SQL test fails with "multiple statements" | the guard is bypassed | `app/analytics/text_to_sql.py` — single statement, allow-listed tables |
| `engine_unavailable` where you expected allow | OPA is not running (fail-closed, by design) | start OPA, or assert the deny in the test |
| Branch error propagates and kills the run | failure returned as an exception | return `{"status": "error", "reason": …}` as a value |
| Slot with no evidence still in the dossier | evidence rule skipped | `enforce_evidence` drops it; re-read `docs/agent-build/invariants.md` §1 |
| `Overfull \hbox` in a LaTeX build | unrelated to this repository | ignore — that belongs to the book toolchain |

## 5. What "verified" means here

A step is verified when a command printed the expected string **in this session**. Screenshots, memory
and "it worked before" are not verification. If you cannot produce the output, report the step as
**blocked** and name the command that failed — that is a better answer than a guess.

```text
step 2  python -m pytest -q -k intake      -> 1 passed        (verified)
step 3  python -m pytest -q -k clarify     -> 3 passed        (verified)
...
```

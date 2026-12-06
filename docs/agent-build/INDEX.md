# docs/agent-build — the agent-sized knowledge base

Read the file that matches the task; do not read all of them. The full reference (code, migrations,
policy packs, proofs) is `MASTER-BUILD-BOOK.md`.

| File | Open it when | Size |
|---|---|---|
| `invariants.md` | you need to know *why* a rule exists, or you are reviewing evidence | 5.7 KB |
| `instantiation.md` | you are adding a new domain: slots, rules, policy, evidence map, effort | 5.5 KB |
| `domain-playbooks.md` | you need a concrete slot/rule/agent/approval/KPI set for a domain | 6.8 KB |
| `code-map.md` | you are writing or moving code: module contracts and allowed I/O | 5.0 KB |
| `operations.md` | SLO, severity, incident template, runbooks, performance and capacity budgets | 5.3 KB |
| `enterprise-answers.md` | a buyer, DPO or security reviewer asked a question | 4.1 KB |
| `../../.github/copilot-instructions.md` | always — the invariants and the gate ladder | 6 KB |
| `../../skills/governed-multi-agent-enterprise/SKILL.md` | you want the portable skill form of all of this | 17 KB |

## Section map into the book

| Topic | Book sections |
|---|---|
| Gate, slots, evidence rule, questions | §5 |
| Fleet, planner, synthesis, failure containment | §6 |
| MCP tool gateway, schema pinning, budget, ledger | §7 |
| Approvals, delegation, resume | §8 |
| Dossier and citations | §9 |
| Metrics, text-to-SQL, cost and CO₂ | §10, §20 |
| Schema, indexes, migrations | §3, §12 |
| Security model, threat table, audit chain | §13 |
| Guardrails and the attack corpus | §13-§14, §36, §42 |
| Multi-user, tenants, quotas, delegation | §17-§19 |
| Deployment, DR, capacity | §12, §38 |
| Agent/prompt lifecycle and evals | §39 |
| Domain-agnostic core (any use case) | §46 |
| Eight domain playbooks | §47 |
| The skill, verbatim | §48 |
| Commercial, performance, assurance | §43-§45 |

<!--
  This file belongs in a repo named exactly after your GitHub fabianguiliani
  (github.com/<fabianguiliani>/<fabianguiliani>). GitHub renders it at the top of your profile.

  Before publishing, replace: fabianguiliani, the email, and the repo links.
-->

### Fabian Guiliani

Backend engineer in Atlanta, GA. I build the unglamorous half of data systems: the vendor integration that survives the vendor, the schema that survives the reload, the scheduled job that fails loudly instead of quietly.

Currently on the AI team at a 12-location restaurant group, where I own the PostgreSQL warehouse and about thirty Node.js services that keep point-of-sale, cost, labor, IoT and guest-facing systems talking to each other. Before that, three years in business intelligence — which is why I care less about whether the pipeline runs and more about whether the number at the end of it is true.

**Working with:** Node.js · PostgreSQL · REST integrations · event-driven architecture · LLM pipelines with guardrails

---

#### Things I've built and can explain

| | |
|---|---|
| **[resilient-http-client](https://github.com/fabianguiliani/resilient-http-client)** | Retries with jitter, token-bucket rate limiting, a circuit breaker, pagination that terminates, durable sync checkpoints. Zero dependencies, 56 tests. |
| **[pg-warehouse-kit](https://github.com/fabianguiliani/pg-warehouse-kit)** | A layered Postgres warehouse — raw → dimensions → marts — with checksum-verified migrations and set-based upserts via `unnest`. Full schema tested against real Postgres in CI. |
| **[magic-link-service](https://github.com/fabianguiliani/magic-link-service)** | One-click email actions: HMAC-signed single-use tokens, idempotent handlers, verified webhooks. GET renders, POST acts — because mail scanners click every link. |
| **[llm-guardrails](https://github.com/fabianguiliani/llm-guardrails)** | An LLM reporting pipeline where the model never computes, every figure must trace to a supplied fact, and a quiet day produces no report at all. |
| **[warehouse-mcp-server](https://github.com/fabianguiliani/warehouse-mcp-server)** | Read-only Postgres access for an LLM over MCP. Three layers of enforcement, and honest about which one actually matters. |

---

#### Opinions these repos are arguments for

- A pipeline you cannot safely re-run is not finished. Idempotency is a constraint in the schema, not a promise in the README.
- A missing cost is `NULL`, never `0`. Zero is a lie that reports 100% margin.
- If an automated report goes out every single day, nobody reads the one that matters. Silence is a feature.
- The dangerous LLM failure is not a wrong opinion, it's a confident wrong number — indistinguishable from a correct one until someone checks, and by then nobody checks.
- Nothing reaches a real recipient before a shadow run and a single-site pilot. I have never regretted the extra two weeks.

📍 Atlanta, GA · 🗣️ English / Spanish · ✉️ fabianguiliani1997@gmail.com

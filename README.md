# ThriftGate — Cost-Cutting LLM Gateway

> One OpenAI-compatible endpoint in front of many model providers that **cuts your LLM bill** with layered caching, smart routing and automatic failover, and **shows you exactly how much you saved.**

*(Project name is a placeholder.)*

```
        Your apps (chatbots, agents, RAG systems)
                         │  base_url = https://gateway.example.com/v1
                         ▼
┌───────────────────────────────────────────────────────────┐
│                       ThriftGate                          │
│  Auth & budgets → Guardrails → Exact cache → Semantic     │
│  cache → Router → Provider pool (retry / failover) → Log  │
└───────────────────────────────────────────────────────────┘
          │              │              │              │
       OpenAI        Anthropic       Gemini       OpenRouter / Groq
```

---

## Why

Teams running AI apps waste money in predictable ways:

- **Repeated questions:** the same (or nearly the same) prompt is paid for again and again.
- **Over-powered models:** "Say hi" goes to the most expensive model.
- **Single-provider fragility:** one provider outage takes the whole app down.
- **No visibility:** the bill arrives and nobody knows which team spent it.

ThriftGate fixes all four without changing app code: switch `base_url` and you're done.

---

## Features

Priority: **P0** = MVP · **P1** = v1 · **P2** = stretch

### 1. Unified, OpenAI-compatible API — P0
- `POST /v1/chat/completions` and `POST /v1/embeddings` in the OpenAI format.
- Works with the official OpenAI SDK, LangChain, LlamaIndex: just change `base_url`.
- Translates requests and responses to and from each provider's native format.
- **Streaming (SSE)** support.
- `GET /v1/models` lists every model available through the gateway.

### 2. Keys, teams & budgets — P0
- **Virtual keys:** each team/app gets its own gateway key (`tg-...`); real provider keys never leave the gateway.
- **Hierarchy:** Organization → Team → Key.
- **Budgets** per key/team (daily / monthly, in USD). On exceed: `block`, `downgrade` (force a cheap model) or `alert-only`.
- **Rate limits** per key: requests/min and tokens/min (Redis token bucket).
- **Model allow-lists** per key (e.g. interns can't call the most expensive model).
- Keys stored **hashed**; provider keys **encrypted at rest**.

### 3. Bring Your Own Key (BYOK) — P1
- Teams can attach **their own provider keys**; the gateway uses them instead of the shared pool.
- Keys encrypted with a master key (AES-GCM / Fernet), never logged, never shown again after creation.
- Spend is still tracked and budgeted per team, even on BYOK keys.

### 4. Layered caching — P0 / P1
Two layers, checked in order:

| Layer | How | Speed | Catches |
|---|---|---|---|
| **Exact cache** (P0) | SHA-256 of normalized `model + messages + params` → Redis | ~1 ms | Identical requests |
| **Semantic cache** (P1) | Embed prompt → vector search in Qdrant → hit if similarity ≥ threshold | ~20–50 ms | Rephrased requests ("When do you open?" ≈ "What are your opening hours?") |

- **Cache scoping:** entries are isolated per team (and optionally per user) so one tenant never sees another's answers.
- **Configurable** threshold, TTL and embedding model per route.
- **Per-request control** via headers: `x-cache: off`, `x-cache-ttl: 600`, `x-cache-scope: user`.
- Cached responses are marked: `x-cache-status: HIT-EXACT | HIT-SEMANTIC | MISS`.
- Streaming responses can be cached and replayed as streams.

#### Never-cache rules (P0)
Requests are **never** cached when:
- They contain **PII** (emails, phone numbers, card-like numbers, ID patterns): detected by regex + optional NER.
- They use **tool/function calls** or depend on live data ("today", "current price", "latest").
- `temperature > 0.7` (the caller wants creativity, not a reused answer).
- The key or route has caching disabled (e.g. medical, legal, per-user data).
- The response was an error, was truncated, or was flagged by a guardrail.

Rules live in `config/cache_rules.yaml` and are unit-tested.

### 5. Smart routing — P1
Send each request to the **cheapest model that can handle it**.
- **Rule-based router (P1):** routes by prompt length, presence of code, keywords, requested tier (`model: "auto"`).
- **Classifier router (P2):** a small fine-tuned classifier (e.g. DistilBERT) predicts `easy / medium / hard` and maps it to model tiers.
- **Model tiers** defined in config:
  ```yaml
  tiers:
    cheap:  [gemini-flash, llama-3-8b@groq]
    medium: [gpt-mini, claude-haiku]
    strong: [gpt-5, claude-opus]
  ```
- Callers can pin a model (no routing) or send `model: "auto"` to let the router decide.
- Every routing decision is logged with its reason, so it can be audited.

### 6. Reliability: retries, fallbacks, failover — P0
- **Fallback chains** per model: `gpt-mini → claude-haiku → gemini-flash`.
- **Retries** with exponential backoff + jitter on 429 / 5xx / timeouts.
- **Circuit breaker** per provider: after N failures, the provider is marked unhealthy and skipped; it's probed again after a cooldown.
- **Health checks** endpoint: `GET /health`, `GET /providers/status`.
- **Chaos switch** (demo): disable any provider from the dashboard to watch failover happen live.

### 7. Observability & dashboard — P0
Every request is logged (metadata by default; prompt bodies only if enabled, with PII redacted).

Dashboard pages:
- **Overview:** requests, total cost, **money saved**, error rate, p50/p95 latency.
- **Savings breakdown:** saved by exact cache / semantic cache / routing.
- **Cost:** by team, key, model, provider, over time.
- **Cache:** hit rate per layer, top cached prompts, threshold tuning view.
- **Routing:** distribution across tiers, decisions with reasons.
- **Reliability:** errors by provider, failover events, circuit-breaker state.
- **Admin:** create teams and keys, set budgets, manage BYOK keys.

Metrics also exported in **Prometheus** format (`/metrics`) for Grafana.

### 8. Budget alerts — P2
- Alert at 50 / 80 / 100% of a budget via email, Slack webhook or generic webhook.
- Daily spend digest per team.
- Anomaly alert: spend in the last hour is 3× the usual rate.

### 9. Quality evaluation — P2
Proves that savings don't hurt answers.
- **Replay mode:** re-run a recorded traffic file through the gateway with caching/routing **on** vs **off**.
- **Quality scoring:** compare answers using embedding similarity + an LLM-as-judge rubric on a sample.
- **Report:** cost saved vs quality change, per feature:

  | Config | Cost | Saved | Quality score | p95 latency |
  |---|---|---|---|---|
  | Baseline (strong model only) | — | 0% | — | — |
  | + Exact cache | — | —% | — | — |
  | + Semantic cache | — | —% | — | — |
  | + Routing | — | —% | — | — |

  *(Fill in with real numbers from replayed traffic.)*
- Semantic-cache **false-hit audit:** sample cache hits and check that the reused answer actually fits the new question.

### 10. Guardrails & security — P1
- PII redaction in logs.
- Max-tokens and max-prompt-size limits per key.
- Request/response size limits, CORS, HTTPS only.
- Audit log of admin actions (key created, budget changed).

---

## Request lifecycle

1. **Auth:** validate virtual key → load team, budget, limits.
2. **Limits:** rate limit + budget check (block / downgrade / allow).
3. **Guardrails:** size limits, PII detection (sets `cacheable = false` if found).
4. **Exact cache:** hash lookup → return on hit.
5. **Semantic cache:** embed → vector search → return on hit above threshold.
6. **Router:** pick model (pinned or `auto`).
7. **Provider call:** with retries, fallback chain, circuit breaker.
8. **Store:** write to caches if cacheable.
9. **Log:** tokens, cost, savings, latency, cache status, routing reason.

---

## Tech stack

| Part | Tool |
|---|---|
| Gateway API | **FastAPI** (async, SSE streaming), `httpx` |
| Database | **PostgreSQL** (teams, keys, budgets, request logs) |
| Exact cache, rate limits | **Redis** |
| Semantic cache | **Qdrant** (or pgvector) |
| Background jobs | **Celery** + Redis (alerts, log aggregation, replay runs) |
| Dashboard | Next.js + charts (or Grafana for metrics) |
| Metrics | Prometheus |
| Deployment | Docker Compose; gateway behind Cloudflare |

---

## Quick start

```bash
git clone https://github.com/<you>/thriftgate.git
cd thriftgate
cp .env.example .env        # add provider keys + MASTER_KEY
docker compose up -d
```

Create a key (admin API or dashboard), then:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="tg-your-virtual-key",
)

resp = client.chat.completions.create(
    model="auto",   # let the router choose, or pin e.g. "gpt-mini"
    messages=[{"role": "user", "content": "What are your opening hours?"}],
)
print(resp.choices[0].message.content)
```

Response headers tell you what happened:

```
x-cache-status: HIT-SEMANTIC
x-routed-model: gemini-flash
x-cost-usd: 0.000000
x-saved-usd: 0.000412
```

---

## Configuration (example)

```yaml
# config/gateway.yaml
providers:
  openai:     { api_key: ${OPENAI_API_KEY} }
  anthropic:  { api_key: ${ANTHROPIC_API_KEY} }
  gemini:     { api_key: ${GEMINI_API_KEY} }
  openrouter: { api_key: ${OPENROUTER_API_KEY} }

fallbacks:
  gpt-mini: [claude-haiku, gemini-flash]

cache:
  exact:    { enabled: true, ttl_seconds: 86400 }
  semantic: { enabled: true, threshold: 0.92, ttl_seconds: 86400,
              embedding_model: text-embedding-small }

routing:
  default_mode: auto
  rules:
    - if: { prompt_tokens_lt: 200, has_code: false }
      tier: cheap
    - if: { has_code: true }
      tier: strong

circuit_breaker:
  failure_threshold: 5
  cooldown_seconds: 30
```

---

## Project structure

```
thriftgate/
├── gateway/
│   ├── api/            # OpenAI-compatible routes, admin routes
│   ├── auth/           # virtual keys, budgets, rate limits
│   ├── cache/          # exact.py, semantic.py, rules.py
│   ├── routing/        # rules router, classifier router
│   ├── providers/      # openai.py, anthropic.py, gemini.py, base.py
│   ├── reliability/    # retries, fallbacks, circuit breaker
│   ├── guardrails/     # PII detection, limits
│   └── logging/        # request logs, cost & savings calc
├── dashboard/          # Next.js app
├── eval/               # replay runner, quality scoring, reports
├── config/             # gateway.yaml, cache_rules.yaml, pricing.yaml
├── tests/
└── docker-compose.yml
```

---

## Roadmap

- [ ] **P0:** OpenAI-compatible endpoint, 3 providers, streaming
- [ ] **P0:** Virtual keys, teams, budgets, rate limits
- [ ] **P0:** Exact cache + never-cache rules
- [ ] **P0:** Retries, fallback chains, circuit breaker
- [ ] **P0:** Request logging + basic dashboard (cost, savings, errors, latency)
- [ ] **P1:** Semantic cache (Qdrant) with per-team scoping
- [ ] **P1:** Rule-based routing with `model: "auto"`
- [ ] **P1:** BYOK with encrypted key storage
- [ ] **P1:** Guardrails (PII redaction, size limits)
- [ ] **P2:** Classifier-based router
- [ ] **P2:** Budget alerts (email / Slack / webhook)
- [ ] **P2:** Replay + quality evaluation report
- [ ] **P2:** Public demo with chaos switch

---

## Definition of done

- Savings **and** quality are measured on replayed traffic, with results in the table above.
- Failover works: shutting off a provider causes no failed user requests.

## License

MIT
# Roadmap

**Every week:** 4-5 DSA problems and 1 system design question practised aloud.

## Month 1: Backend foundations + system design

| Week | Focus | Build |
|------|-------|-------|
| 1 | Python asyncio, FastAPI in depth, Pydantic v2, SSE/WebSocket streaming, REST design (idempotency, pagination) | FastAPI skeleton with JWT auth and an SSE streaming endpoint |
| 2 | Postgres (indexes, EXPLAIN, isolation, pooling), Redis (caching, rate limiting, locks) | Postgres + Redis cache + sliding-window rate limiter |
| 3 | Kafka/SQS, idempotent consumers, DLQ, outbox; retries/backoff, circuit breakers, timeouts | Async worker queue for background jobs |
| 4 | Docker, K8s basics (Deployment, HPA, probes), AWS. Design: rate limiter, URL shortener, notifications, chat | Docker Compose for everything, basic CI |

**Checkpoint:** whiteboard a rate limiter and a chat system in 40 minutes each.

## Month 2: LLM core + RAG

| Week | Focus | Build |
|------|-------|-------|
| 5 | Tokenization, attention, context window, temperature/top-p, prefill vs decode, RAG vs fine-tuning vs prompting, LoRA. Karpathy's GPT video | No code: one page per concept in my own words |
| 6 | Provider APIs, structured output, tool calling, streaming, retries/fallback, prompt + semantic caching, cost tracking | LLM gateway: 2 providers, fallback, per-user quotas, cost logging |
| 7 | Parsing, chunking, embeddings, pgvector, HNSW basics | Upload -> worker -> chunk -> embed -> pgvector |
| 8 | Hybrid search (BM25 + vector, RRF), reranking, query rewriting, per-user ACLs, citations | Q&A endpoint: hybrid search, reranker, permissions, streamed cited answers |

**Checkpoint:** answer "design an enterprise RAG system" end to end, including multi-tenancy.

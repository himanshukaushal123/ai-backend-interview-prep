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
| 7 | Document extraction (digital vs scanned PDFs, OCR, tables, layout, DOCX/HTML, measuring extraction quality), chunking, embeddings, pgvector, HNSW basics | Upload -> worker -> extract -> chunk -> embed -> pgvector |
| 8 | Hybrid search (BM25 + vector, RRF), reranking, query rewriting, per-user ACLs, citations | Q&A endpoint: hybrid search, reranker, permissions, streamed cited answers |

**Checkpoint:** answer "design an enterprise RAG system" end to end, including multi-tenancy.

## Month 3: Agents + evals

| Week | Focus | Build |
|------|-------|-------|
| 9 | Agent patterns (ReAct, router, plan-execute), workflows vs agents, agent loop without a framework, step/cost limits | Hand-written agent with 4-5 tools (search docs, query DB, create ticket...) |
| 10 | MCP servers, LangGraph or one provider's agent SDK, durable state, human approval for write actions | Tools exposed through an MCP server; approval step + checkpointing |
| 11 | Golden datasets, retrieval metrics (recall@k, MRR), faithfulness/relevance, LLM-as-judge and its biases | 50-100 question eval set; separate scripts for retrieval and answers |
| 12 | Agent evals (tool choice, trajectory), evals in CI, A/B and shadow testing concepts | GitHub Action that fails a PR if eval scores drop |

**Checkpoint:** answer "how would you switch to a cheaper model safely?" with numbers from my own project.

## Month 4: Observability, security, inference + start applying

| Week | Focus | Build |
|------|-------|-------|
| 13 | OpenTelemetry, Prometheus/Grafana, LLM tracing (Langfuse), TTFT/p95/cost metrics, PII redaction in logs | Full trace per request (retrieval -> LLM -> tools); Grafana dashboard |
| 14 | OWASP LLM Top 10, direct + indirect prompt injection, least-privilege tools, tenant isolation in caches/vector DB, guardrails | Prompt-injection cases in the eval suite; output validation |
| 15 | KV cache, PagedAttention, continuous batching, quantization, VRAM math, latency vs throughput | Run a 7-8B model on vLLM (cloud GPU for a few hours, or a small model locally) |
| 16 | Self-hosting vs API break-even, model routing, GPU autoscaling concepts | Route it through the gateway; k6 load test; short benchmark summary |

**From week 14, start applying.** Update the resume with the project and its metrics. Lower-priority companies first, so early interviews are practice.

## Month 5: Polish + interview mode

| Week | Focus |
|------|-------|
| 17 | Capstone design doc (architecture diagram, trade-offs, real metrics), README cleanup, 3-minute demo video |
| 18 | AI system design: ChatGPT-style chat, LLM gateway, support agent, semantic search over 100M docs, eval platform. 2 mock interviews |
| 19 | Backend system design revision, DSA weak areas, 6-8 STAR stories |
| 20 | Full mock loops (coding, backend design, AI design, project deep-dive). Interview at target companies |

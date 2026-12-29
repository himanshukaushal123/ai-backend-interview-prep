# Week 1: async Python, FastAPI, streaming, REST

## Plan

| Day | Theory | Practical |
|-----|--------|-----------|
| 1 | [Self-test](self-test.md) | Task 0 |
| 2 | asyncio gaps | Task 1 |
| 3 | FastAPI + Pydantic gaps | Task 2 |
| 4 | SSE vs WebSocket, disconnects | Task 3 |
| 5 | Idempotency, pagination | Task 4 |
| 6 | | Review fixes, remaining DSA |
| 7 | Mock Q&A | URL shortener design, aloud, 40 min |

Data stays in memory this week. Postgres and Redis replace it in week 2, so keep storage behind its own class.

## Tasks

### Task 0: project setup
Python 3.12, FastAPI, uvicorn, pytest, httpx, ruff.
- [ ] `GET /health` returns `{"status": "ok"}`
- [ ] One passing test for it
- [ ] Settings come from environment variables; `.env` is not committed

### Task 1: bounded concurrency (`app/core/concurrency.py`)
Write `bounded_gather(coros, limit, timeout)`.
- [ ] Never more than `limit` running at once, proved by a test
- [ ] Results come back in input order
- [ ] One failure or timeout does not lose the other results
- [ ] Cancelling the caller cancels the children

### Task 2: JWT auth
`POST /auth/register`, `POST /auth/login`, `GET /me`.
- [ ] Passwords hashed with argon2 or bcrypt, without blocking the event loop
- [ ] Short-lived access token with `sub`, `iat`, `exp`; algorithm pinned when decoding
- [ ] `get_current_user` is a dependency
- [ ] Tests: expired, tampered and missing tokens all return 401
- [ ] Login does not reveal whether the email exists

### Task 3: SSE streaming
`POST /chat/stream` (authenticated) streams fake LLM tokens from an async generator.
- [ ] Events: `token`, `done`, `error`, each with JSON data
- [ ] Generation stops when the client disconnects, shown in the logs
- [ ] Heartbeat during silent gaps
- [ ] An error mid-stream reaches the client as an `error` event
- [ ] The token source can be swapped for a real provider in week 6

### Task 4: idempotency and pagination
`POST /conversations` and `GET /conversations`.
- [ ] Same `Idempotency-Key` and body: original response, no duplicate
- [ ] Same key, different body: rejected
- [ ] Two simultaneous requests with one key create one row, proved by a test
- [ ] Opaque cursor pagination, stable when rows are added between pages
- [ ] Users only see their own conversations

## DSA: hash maps, two pointers, sliding window
- [ ] Group Anagrams (49)
- [ ] Top K Frequent Elements (347)
- [ ] 3Sum (15)
- [ ] Longest Substring Without Repeating Characters (3)
- [ ] Product of Array Except Self (238)

25 minutes each before asking for a hint. Say the approach and complexity aloud before coding.

## System design: URL shortener
Requirements (5 min), estimates (5), API + data model (10), architecture (10), deep dive and failures (10).

## Done when
- [ ] Every self-test question is an A
- [ ] All tasks reviewed
- [ ] I can explain every line in `app/`

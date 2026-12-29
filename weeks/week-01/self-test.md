# Week 1 self-test

45 minutes, no searching. Answer in 1-3 sentences and mark each one:
**A** = could defend it under follow-ups, **B** = shaky, **C** = don't know.

## asyncio
1. How long does this take, and why? What changes with `await asyncio.sleep(1)`?
   ```python
   async def fetch(n):
       time.sleep(1)
       return n

   await asyncio.gather(*(fetch(i) for i in range(3)))
   ```
2. What is the difference between a coroutine and a Task? When does each start running?
3. One of five coroutines in `gather` raises. What happens to the other four? How does `TaskGroup` differ?
4. How do you call 1,000 URLs with at most 20 in flight?
5. What does cancelling a task actually do? Why is swallowing `CancelledError` a bug?
6. asyncio, threads or processes: which one for 500 slow HTTP calls, a blocking DB driver, and PDF parsing?

## FastAPI
7. What does FastAPI do differently for `def` and `async def` endpoints? Which mistake freezes the whole server?
8. How does a `yield` dependency work, and what is it good for?
9. Where would you create a shared HTTP client or DB pool, and why not per request?
10. When is `BackgroundTasks` the wrong choice?

## Pydantic v2
11. `field_validator` vs `model_validator`; `mode="before"` vs `mode="after"`?
12. How do you accept a partial update (PATCH) and tell "not sent" from "sent as null"?

## Streaming
13. SSE vs WebSocket: which one for LLM token streaming, and why?
14. The client closes the tab mid-stream. What should the server do, and why does it matter for LLM cost?
15. SSE works locally, but in production all tokens arrive at once. What is the likely cause?

## REST and auth
16. A client times out on `POST /payments` and retries. How do you prevent a double charge? What if both requests arrive at the same moment?
17. Offset vs cursor pagination: what goes wrong with offset on a large, changing table?
18. What is inside a JWT? Is it encrypted? How do you revoke one before it expires?
19. When do you return 401, 403, 404, 409 and 422?

## My answers

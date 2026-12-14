# Idempotency
Same request → same result, safe to retry.
- Use idempotency keys for POST
- Natural for PUT/DELETE
- Store processed keys with TTL

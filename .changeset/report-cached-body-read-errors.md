---
"@shopify/hydrogen": patch
---

Report cached response body read failures instead of returning an empty body. A timeout or caller abort during the body now keeps its error type, and `staleIfError` serves the stale entry when the refresh body fails to read.

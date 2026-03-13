
## 2025-02-20 - [Cache high-frequency file I/O]
**Learning:** Found a specific bottleneck where `fs.readFileSync` was used to check mappings for phone numbers repeatedly (such as WhatsApp LIDs) on the synchronous hot path per inbound message. Since Node is single threaded, doing many `fs.readFileSync` calls blocks the event loop significantly.
**Action:** When working with repetitive disk checks (even negative hits where the file doesn't exist) on the event loop, use a bounded in-memory `Map` LRU cache to save both missing files (negative lookups) and correct ones to prevent blocking I/O calls for repetitive data patterns.

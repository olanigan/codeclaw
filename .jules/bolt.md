## 2026-03-06 - [Cache LID Mapping]
**Learning:** Synchronous file system reads (`fs.readFileSync`) in hot paths like WhatsApp LID resolution can block the Node.js event loop and degrade high-concurrency performance.
**Action:** Implemented an in-memory `Map` LRU cache (max size 1000) for positive LID to E164 lookups inside `src/utils.ts` to ensure O(1) non-blocking resolution. Added `_clearLidCacheForTest` to ensure test isolation.

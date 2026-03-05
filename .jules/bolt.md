## 2024-05-24 - Cache LID reverse mappings to prevent event loop blocking
**Learning:** `fs.readFileSync` used for resolving LID to E164 mappings was called frequently (once per inbound message or lookup), leading to synchronous file system reads that blocked the event loop.
**Action:** Introduced an in-memory `Map` cache for LID lookups. For stateful utilities in Node.js modules, test isolation must be maintained by exporting a cleanup function (e.g., `_clearLidCacheForTest`) and calling it in `afterEach` hooks in the corresponding test files.

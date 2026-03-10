## 2025-02-13 - [Optimize LID to E164 Mapping Cache]

**Learning:** `jidToE164` frequently reads the LID reverse mapping JSON file from disk synchronously. This operation can be costly when processing many messages or looking up users, causing unnecessary I/O blocking. The `memory` guidelines mention: "LID to E164 mappings in `src/utils.ts` utilize an in-memory Map cache (max size 1000) for positive lookups; stateful utils must export cleanup functions (e.g., `_clearLidCacheForTest`) to ensure test isolation." I should implement this caching strategy in `jidToE164` / `readLidReverseMapping`.
**Action:** Implement an in-memory Map cache (max size 1000) in `src/utils.ts` for LID to E164 mapping and expose `_clearLidCacheForTest`.

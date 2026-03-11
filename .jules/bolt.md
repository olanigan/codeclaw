## 2026-02-20 - Fault-Tolerant Parallel Directory Scanning

**Learning:** When parallelizing directory scans across multiple paths (e.g., `scanLaunchdDir` or `scanSystemdDir`), using `Promise.all` can fail fast if a single directory is missing, thereby dropping valid results from other valid directories. This is a common pattern in cross-platform service inspection where some directories might optionally exist.
**Action:** Use `Promise.allSettled` instead of `Promise.all` for parallel directory scans to maintain fault tolerance and safely aggregate results from successful reads.

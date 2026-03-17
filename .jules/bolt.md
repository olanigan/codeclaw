## 2024-05-24 - [Avoid .map().find() Anti-Pattern for Candidate Extraction]

**Learning:** In performance-critical loops or high-frequency candidate extractions, chaining `.map(transform).find(Boolean)` allocates an intermediate array and processes all elements even when an early match is present. In this codebase, this pattern was found to bottleneck candidate resolution loops (e.g., `sessions.preview`, identity resolution, group policy evaluation).
**Action:** Replace `.map().find(Boolean)` chains with manual `for...of` loops to allow immediate short-circuiting and eliminate intermediate array allocations.

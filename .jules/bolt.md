## 2025-02-20 - [Performance Optimization: Replacing `.map().find(Boolean)` with `for...of` loop]
**Learning:** For performance-critical array processing (e.g., candidate extraction), replacing `.map().find(Boolean)` with a manual `for...of` loop provides measurable efficiency gains by enabling early exit and avoiding intermediate array allocations.
**Action:** Use a `for...of` loop with an early `break` for candidate extraction instead of the `.map().find(Boolean)` anti-pattern.

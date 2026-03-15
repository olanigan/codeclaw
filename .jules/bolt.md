## 2025-03-15 - [Anti-pattern: map.find(Boolean) vs for...of]

**Learning:** The `.map().find(Boolean)` pattern requires allocating a new array for the entire input before returning the first truthy value. In performance-critical paths, especially those executed frequently, this overhead is measurable and inefficient. A `for...of` loop avoids intermediate allocations and supports early returns.
**Action:** When finding the first truthy mapped value, always use a `for...of` loop with a break instead of `.map().find()`.

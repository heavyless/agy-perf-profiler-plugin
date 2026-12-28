---
name: perf-audit
description: Systematic CPU, memory, and algorithmic performance audit with before/after benchmarking across C++, Python, and Node.js.
---

# Performance Audit Playbook

1. **Reproduce & Baseline**: Run a deterministic benchmark (e.g. `hyperfine`, `perf stat`, `cProfile`, or `node --cpu-prof`). Record median and p95.
2. **Locate Bottlenecks**:
   - Hidden `O(n^2)` loops, repeated sorting/hashing, regex recompilation inside loops.
   - Excessive heap allocations, string concatenation in hot loops, unnecessary deep copies.
   - Blocking I/O or unbatched network/DB calls.
3. **Optimize Cleanly**: Apply the highest-leverage fix first while keeping code readable and behavior identical.
4. **Verify**: Re-run tests + the exact baseline benchmark and report the delta (ms, %, memory).

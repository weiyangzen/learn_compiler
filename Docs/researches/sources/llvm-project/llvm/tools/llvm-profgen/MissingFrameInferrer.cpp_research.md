# Research: sources/llvm-project/llvm/tools/llvm-profgen/MissingFrameInferrer.cpp

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/MissingFrameInferrer.cpp`
Purpose: infers omitted stack frames by searching for unique tail-call paths between observed frames.

Important symbols/configuration:
- CLI option: `MaximumSearchDepth`.
- Stats track unique/multiple/unreachable tail-call path cases and tail-call graph structure.
- `initialize()` refines static call/tail-call edges using sampled branch data, then materializes function-level edge maps.
- `computeUniqueTailCallPath(...)` has two overloads:
  - address-to-function entry via tail-call instruction map,
  - function-to-function DFS with caching.
- `inferMissingFrames(uint64_t From, uint64_t To, ...)` attempts direct-call or unique-tail-path recovery.
- `inferMissingFrames(const Context&, NewContext&)` applies pairwise inference across a whole context stack.

Dependencies:
- Uses `ProfiledBinary` for address→function mapping, `PerfReader` sample counters for dynamic branch evidence, LLVM stats/debug helpers, and `DenseSet`/`SmallVector`.

Integration role:
- Improves reconstructed call contexts before profile generation, especially for tail-call-heavy code where frame-pointer or unwinder output omits frames.

Risks:
- Only unique paths are accepted; multi-path reachability is treated as unusable, favoring precision over coverage.
- Search is bounded by `MaximumSearchDepth`; deep valid chains can be missed.
- Correctness depends on tail-call edge quality from static analysis plus optional dynamic refinement.
- Cached reachability is path-sensitive enough to require cycle/visiting handling; subtle graph changes can alter results.

Study notes:
- The core design is “recover only if confidence is high.”
- `initialize()` replacing static edges with dynamic sampled ones is important: inference quality follows perf coverage.

# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/BoundsChecking.cpp

Source group: `group-006664-98b0fdf49222`
Grouped report: `Docs/researches/groups/group-006664-98b0fdf49222_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/BoundsChecking.cpp`
Purpose: inserts runtime bounds checks before memory-touching instructions using object-size/offset analysis, trapping or calling a UBSan-style runtime handler on failure.

Important symbols/configuration:
- Hidden option `bounds-checking-single-trap` enables reuse of one trap block per function in compatible modes.
- `BoundsCheckingPass::Options` drives behavior: raw trap vs runtime handler (`Opts.Rt`), merge behavior, and optional `GuardKind`.
- `getBoundsCheckCond()` computes overflow conditions from `ObjectSizeOffsetEvaluator` plus `ScalarEvolution` range reasoning. It checks:
  - signed `offset >= 0` when needed,
  - unsigned `size >= offset`,
  - unsigned `size - offset >= needed_size`.
- `InsertTrap()` chooses between `llvm.trap` and `llvm.ubsantrap`; `InsertCall()` emits a named runtime handler such as `__ubsan_handle_local_out_of_bounds[_minimal][_abort|_preserve]`.

Dependencies/integration role:
- Operates as a function pass over loads/stores/atomic cmpxchg/atomic rmw, ignoring volatile operations.
- Uses `TargetLibraryInfo`, `ScalarEvolution`, `ObjectSizeOffsetEvaluator`, `TargetFolder`, and LLVM intrinsics including `allow_ubsan_check`.
- `insertBoundsCheck()` splits the current block at the checked instruction, creates/obtains a trap block, and branches to trap or continuation.

Risks:
- If object size/offset are not both known, checks are not inserted (`ChecksUnable`), so coverage is partial by analysis precision.
- CFG rewriting is invasive: per-check block splitting can increase CFG complexity substantially unless merging/reuse options are used.
- Runtime-call mode with `MayReturn` branches back to continuation, so caller-visible semantics depend on the chosen handler.
- Preserving all registers is only applied for returning runtime handlers and duplicates logic noted elsewhere in Clang codegen.

Study notes:
- The pass is intentionally local and conservative; it does not try to prove more than exact underlying size/offset.
- `BuilderTy` always sets `nosanitize` metadata on inserted IR to avoid recursive sanitizer instrumentation.

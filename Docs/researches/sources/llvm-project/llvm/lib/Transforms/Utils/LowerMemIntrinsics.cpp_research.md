# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LowerMemIntrinsics.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerMemIntrinsics.cpp`
Purpose: expands memcpy/memmove/memset/memset.pattern and atomic memcpy intrinsics into loops and straight-line IR, with TTI-driven access widths and optional profile-informed branch metadata.

Important symbols/configuration:
- Core loop skeleton builder: `insertLoopExpansion`, which creates main/residual loop CFG and returns insertion/index points.
- Helpers `getRuntimeLoopRemainder` and `getRuntimeLoopUnits` optimize trip-count arithmetic.
- Memcpy: `createMemCpyLoopKnownSize`, `createMemCpyLoopUnknownSize`; attach alias-scope/noalias metadata when overlap is proven impossible.
- Memmove: `createMemMoveLoopKnownSize`, `createMemMoveLoopUnknownSize`; choose forward/backward copy via pointer comparison and may cast pointers to a common address space.
- Memset: `createMemSetLoopKnownSize`, `createMemSetLoopUnknownSize`, `createMemSetPatternLoop`; `createMemSetSplat` builds widened splat values.
- Entry points: `expandMemCpyAsLoop`, `expandMemMoveAsLoop`, `expandMemSetAsLoop`, `expandMemSetPatternAsLoop`, `expandAtomicMemCpyAsLoop`.
- External `ProfcheckDisableMetadataFixes` affects average-trip-count use and branch weight emission.

Dependencies:
- `TargetTransformInfo` drives lowering types and residual decomposition.
- Optional `ScalarEvolution` helps prove memcpy non-overlap.
- Uses profile metadata utilities and basic block splitting helpers.

Integration role:
- Common backend-independent lowering path from memory intrinsics into explicit IR, used when a target or later pass wants loops instead of intrinsics/libcalls.

Risks:
- Correctness depends on subtle distinctions between type store size and alloc size; the file explicitly avoids GEP-by-element when sizes differ.
- Memmove across different address spaces is only lowered when aliasing or addrspacecast legality is understood.
- Atomic memcpy lowering supports only non-vector loop op types and sizes divisible by element size.
- Branch weights are heuristic/profile-derived; wrong metadata affects profitability, not correctness.

Study notes:
- `insertLoopExpansion` is the reusable CFG generator; most other routines just fill the produced loop bodies.
- The memmove lowering is the most complex part because it must preserve overlap semantics and residual ordering.
- The comments around store-vs-alloc size are important for ABI-correct byte coverage.

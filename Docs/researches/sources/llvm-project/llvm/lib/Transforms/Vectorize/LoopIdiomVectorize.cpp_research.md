# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopIdiomVectorize.cpp

Source group: `group-006698-f7cd1c88228d`
Grouped report: `Docs/researches/groups/group-006698-f7cd1c88228d_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoopIdiomVectorize.cpp`
Purpose: implements a specialized loop pass that recognizes two narrow idioms the general loop vectorizer does not reliably handle yet: byte-wise first-mismatch scans and `find_first_of`-style first-match scans over byte arrays. It rewrites scalar loop CFG into new vector/scalar fallback CFGs with explicit runtime safety checks.

Important symbols/configuration:
- `DisableAll`, `DisableByteCmp`, `DisableFindFirstByte`, `ByteCmpVF`, `LITVecStyle`, `VerifyLoops` are hidden CLI knobs controlling enablement, VF, masked vs predicated lowering, and loop verification.
- `LoopIdiomVectorizePass::run` wires loop analyses and remark emission, then delegates to `LoopIdiomVectorize::run`.
- `LoopIdiomVectorize::recognizeByteCompare` and `recognizeFindFirstByte` are strict structural matchers; they reject almost any CFG/instruction shape deviation.
- `expandFindMismatch` / `createMaskedFindMismatch` / `createPredicatedFindMismatch` build the replacement vector loop for mismatch search.
- `expandFindFirstByte` builds a new outer+inner vector loop around `llvm.experimental.vector.match`.
- `fixSuccessorPhis` repairs exit PHIs after CFG surgery.

Dependencies:
- Uses `LoopVectorizeHints` from legality to honor loop metadata and vectorization-disable hints.
- Heavy IR surgery via `IRBuilder`, `SplitBlock`, `DomTreeUpdater`, `LoopInfo`, `DominatorTree`.
- Target gating via `TargetTransformInfo`: scalable vector support, minimum page size, intrinsic cost.
- Uses vector intrinsics such as `get_active_lane_mask`, `vp_load`, `vp_cttz_elts`, `experimental_vector_match`, `experimental_cttz_elts`.

Integration role:
- Runs before or alongside general loop vectorization as an opportunistic canonicalization-by-replacement pass.
- Preserves correctness by inserting runtime checks for page-boundary crossing and by building scalar fallback loops.
- Emits remarks through `OptimizationRemarkEmitter`, but mostly relies on debug logging and legality-style gating rather than broad diagnostics.

Risks:
- Pattern matching is intentionally brittle: fixed block counts, fixed instruction count ceilings, specific PHI/add/GEP/load/branch structure, mostly 32-bit IVs.
- Correctness depends on manual CFG/LCSSA maintenance; code explicitly updates DT/LI and optionally verifies loops, which signals transformation fragility.
- Page-boundary safety model depends on `TTI::getMinPageSize`; unsupported or odd targets simply disable the transform.
- Some comments/TODOs show missing cases: 64-bit IVs, inverse predicates, post-compare increments, more general PHI exits, configurable VF for `find_first_of`.

Study notes:
- Read this as “targeted CFG synthesis”, not normal vectorization: it builds whole replacement loops by hand.
- Compare masked vs predicated lowering paths; they implement the same search semantics with different intrinsic families.
- The pass shows how LLVM handles early-exit vectorization today when legality/costing in the general vectorizer is insufficient.

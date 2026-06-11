# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/ExpandMemCmp.cpp

Source group: `group-006672-98599e678f8f`
Grouped report: `Docs/researches/groups/group-006672-98599e678f8f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/ExpandMemCmp.cpp`
- Purpose: expands `memcmp`/`bcmp` calls with constant size into inline load/compare control flow tailored to target-supported load sizes and optimization goals.
- Important symbols/config: `MemCmpExpansion` encapsulates decomposition and IR construction; `LoadEntry` records `{load size, offset}`; `computeGreedyLoadSequence()` and `computeOverlappingLoadSequence()` pick load plans; `optimiseLoadSequence()` folds allowed tails. User-visible knobs include `memcmp-num-loads-per-block`, `max-loads-per-memcmp`, and `max-loads-per-memcmp-opt-size`. Stats track rejected and inlined calls.
- Dependencies: driven by `TargetTransformInfo::enableMemCmpExpansion`, `TargetLibraryInfo`, `DataLayout`, optional `ProfileSummaryInfo`/`BlockFrequencyInfo` for size heuristics, and optional `DominatorTree` updates via `DomTreeUpdater`. Uses constant folding, block splitting, branch-weight utilities, and instruction simplification.
- Integration role: scalar/libcall-lowering optimization pass under new PM (`ExpandMemCmpPass::run`) that replaces selected libcalls with explicit IR, then simplifies resulting blocks. It skips sanitized functions to preserve sanitizer interception.
- Risks: correctness is sensitive to endian handling, byte-swap insertion, alignment/offset calculations, and special-case lowering when only zero-equality matters. The block-structured multi-load expansion mutates CFG and requires DT maintenance when available. Size/profitability is target- and profile-sensitive, so many cases intentionally bail out.
- Study notes: understand the three expansion modes separately: zero-equality fast path, one-block general path, and multi-block early-exit path. The target hook decides whether expansion is even desirable.

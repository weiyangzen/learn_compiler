# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/CorrelatedValuePropagation.cpp

Source group: `group-006671-47c7effb09c5`
Grouped report: `Docs/researches/groups/group-006671-47c7effb09c5_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/CorrelatedValuePropagation.cpp`
Purpose: classic CVP pass that uses `LazyValueInfo` and constant-range reasoning to propagate edge/CFG-derived facts into local IR simplifications, predicate rewrites, dead switch cases, and attribute/no-wrap deductions.

Important symbols/configuration:
- Many `STATISTIC`s track simplification classes: phis/selects/cmps, division narrowing, signed-to-unsigned rewrites, no-wrap deductions, intrinsic simplifications, range/nonnull inference.
- `getConstantAt()` and `getValueOnEdge()` are key LVI helpers for block/edge-specific value resolution.
- Main transforms are split into targeted helpers: `processSelect`, `processPHI`, `processCmp`, `processSwitch`, `processAbsIntrinsic`, `processCmpIntrinsic`, `processMinMaxIntrinsic`, `processOverflowIntrinsic`, `processSaturatingInst`, `processSDivOrSRem`, `processUDivOrURem`, `processAShr`, `processSExt`, `processSIToFP`, `processBinOp`, `processAnd`, `processTrunc`.
- `runImpl()` does a preorder DFS over reachable blocks, then opportunistically infers a function return range attribute.

Dependencies:
- Primary analysis is `LazyValueInfo`; also relies on `DominatorTree`, `InstructionSimplify`, `ValueTracking`, `DomTreeUpdater`, `ConstantRange`, and local CFG simplifiers.
- Uses `IRBuilder` for replacement construction and `SwitchInstProfUpdateWrapper` plus domtree updates when mutating switches.

Integration role:
- This pass is a bridge between path-sensitive analysis and scalar canonicalization: it rewrites instructions in place, folds terminators, marks argument/return attributes, and deduces nowrap/nonneg metadata that later passes can exploit.
- Notable interactions include replacing signed ops with unsigned when ranges prove non-negativity, reducing divide widths, and converting overflow/saturating intrinsics to ordinary arithmetic when safe.
- It preserves domtree and nominally preserves LVI, then deliberately `abandon`s `LazyValueAnalysis` to avoid downstream memory/invalidation cost.

Risks:
- Many rewrites rely on poison/undef discipline; code contains explicit guards such as `isGuaranteedNotToBePoison`, `freeze`, and selective `UndefAllowed` usage.
- Division narrowing/expansion logic is subtle around signed min/-1 UB and around range-based single-iteration `urem` expansion.
- Switch simplification mutates CFG and PHIs; domtree maintenance correctness matters.
- Some transformations optimize for canonicality and later passes, but may increase IR size transiently, especially expanded `udiv/urem`.

Study notes:
- The file is best read as a catalog of LVI-powered local rewrites rather than one algorithm.
- Start with `runImpl()` to see dispatch, then inspect the arithmetic family (`processSDivOrSRem`, `processUDivOrURem`, `processBinOp`) and the intrinsic family (`processCallSite` subtree).
- Compare this pass with `ConstraintElimination`: CVP is range/LVI-driven and broader in rewrite types, while ConstraintElimination is dominator-constraint driven and more proof-centric.

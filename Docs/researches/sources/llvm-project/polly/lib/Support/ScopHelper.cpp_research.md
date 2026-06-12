# Research: sources/llvm-project/polly/lib/Support/ScopHelper.cpp

## Purpose

`ScopHelper.cpp` implements shared utilities for manipulating regions, expanding SCEVs into generated IR, checking hoistability and synthesizability, handling loop metadata, and recording assumptions. It provides low-level services used throughout Polly's analysis and code generation.

## Important APIs and Data Structures

- Region utilities: `simplifyRegion`, `splitEntryBlockForAlloca`, and internal entry/exit split helpers.
- Assumption API: `recordAssumption`.
- `ScopExpander` rebuilds original SCEVs for a generation `ScalarEvolution` and expands them with `SCEVExpander`.
- IR/SCoP helpers: `expandCodeFor`, `getLoopSurroundingScop`, `getNumBlocksInLoop`, `getNumBlocksInRegionNode`, `getRegionNodeLoop`, `isHoistableLoad`, `isIgnoredIntrinsic`, `canSynthesize`, and `getUseBlock`.
- Metadata helpers: `findMetadataOperand`, `getBooleanLoopAttribute`, `getOptionalIntLoopAttribute`, `hasDisableAllTransformsHint`, `getIslLoopAttr`, `createIslLoopAttr`, `isLoopAttr`, and `getLoopAttr`.

## Control Flow

Region simplification splits incoming and outgoing edges to make a simple region and updates `DominatorTree`, `LoopInfo`, and optionally `RegionInfo`. `ScopExpander` visits original SCEVs, remaps values and loops into the generated function, clones safe instructions when needed, and emits guarded division/remainder code. Hoistability checks prove address invariance and absence of dominating writes. Metadata helpers scan loop ID operands and attach `BandAttr` pointers to ISL ids.

## Dependencies

The implementation depends on Polly `Options`, `ScopInfo`, `SCEVValidator`, LLVM loop/region/dominator/scalar-evolution analyses, `BasicBlockUtils`, `LoopUtils`, and `ScalarEvolutionExpander`. It also depends on ISL C++ ids for loop metadata attachment.

## Integration Points

SCoP detection uses region simplification, ignored-intrinsic checks, debug-call handling, and hoistability. Code generation uses `expandCodeFor` and alloca-entry splitting. Schedule optimization and manual transformations preserve loop metadata through ISL ids created here. `VirtualInstruction.cpp` and SCEV code use `getUseBlock`, `canSynthesize`, and assumption recording.

## Risks

CFG edits must keep dominance, loop, and region analyses synchronized. `ScopExpander` explicitly handles the difference between original and generated `ScalarEvolution`; mixing those objects can violate SCEV ownership assumptions. Division expansion must prevent zero divisors. ISL id user pointers own heap-allocated `BandAttr` objects, so freeing callbacks and id identity must remain consistent. Hoistability is conservative but must not miss writes that invalidate invariant-load assumptions.

## Test and Build Signals

Tests should cover region entry/exit splitting, alloca-entry splitting, SCEV expansion into outlined and non-outlined code, invariant-load hoisting, unreachable loop blocks, ignored intrinsics, debug-call allowances, and loop metadata propagation. Build signals include compatibility with LLVM's region, loop, and metadata APIs.

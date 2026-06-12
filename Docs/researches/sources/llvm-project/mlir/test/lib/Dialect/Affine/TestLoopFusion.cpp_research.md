# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestLoopFusion.cpp

## Purpose
Supplies `test-loop-fusion`, a FuncOp pass for testing affine loop dependence checks, slice computation, and loop-fusion utilities.

## Important APIs/Data Structures
- Options include `test-dependence-check`, `test-slice-computation`, and `test-loop-fusion-utilities`.
- Uses `canFuseLoops`, `fuseLoops`, and dependence-check helpers from Affine loop fusion utilities.
- `TestLoopFusion` is a pass wrapper over functions.

## Control Flow
Depending on options, the pass either prints/checks dependence information, computes fusion slices, or applies fusion utilities to candidate affine loop pairs. Failures are surfaced through diagnostics or pass failure.

## Dependencies
- Affine analysis utilities, Affine IR, LoopFusionUtils, LoopUtils, Func dialect ops, Pass support, and LLVM command-line options.

## Integration Points
- Registered by `registerTestLoopFusion()`.
- Used by Affine lit tests that need direct access to lower-level fusion utility behavior.

## Risks
- Fusion legality is dependence-sensitive; minor changes in dependence analysis can alter expected output.
- Command-line modes select different code paths, so tests must cover each mode explicitly.

## Test/Build Signals
Build signal is linkage with affine analysis/utility libraries. Runtime signal is fused loop IR or printed dependence/slice diagnostics.

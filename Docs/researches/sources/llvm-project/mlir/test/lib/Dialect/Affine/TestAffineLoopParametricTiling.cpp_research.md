# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestAffineLoopParametricTiling.cpp

## Purpose
Provides a test pass for affine parametric tiling where tile sizes are supplied as SSA parameters rather than constants.

## Important APIs/Data Structures
- `TestAffineLoopParametricTiling` operates on `func::FuncOp`.
- `checkIfTilingParametersExist` validates that the loop band has usable tiling parameters.
- `tilePerfectlyNestedParametric` performs the tiling transformation.

## Control Flow
The pass searches for perfectly nested affine loop bands, validates that symbolic tile-size parameters are present, and calls the parametric tiling utility. Missing parameters or tiling failure causes pass failure.

## Dependencies
- Affine IR, affine loop utilities, affine transform pass declarations, and Func dialect ops.

## Integration Points
- Registered by `registerTestAffineLoopParametricTilingPass()`.
- Runs as a test-only pass over affine loop nests in the Affine test library.

## Risks
- The utility expects perfect nesting; imperfect nests are not a valid signal for this test.
- Parametric tile parameter discovery is shape-sensitive and may break if marker conventions change.

## Test/Build Signals
Expected signal is transformed affine loops with parameterized tile sizes, or a pass failure when the preconditions are not met.

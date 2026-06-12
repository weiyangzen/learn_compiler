# Research: sources/llvm-project/mlir/test/lib/Dialect/Affine/TestAffineLoopUnswitching.cpp

## Purpose
Implements the affine loop-unswitching test pass for moving invariant affine conditionals out of loops.

## Important APIs/Data Structures
- `TestAffineLoopUnswitching` is the pass wrapper.
- Uses affine analysis utilities, Affine IR, affine utility helpers, and transform pass support.

## Control Flow
The pass walks affine loops, identifies unswitchable affine conditionals through utility routines, applies the unswitch transformation, and relies on pass infrastructure for traversal and failure handling.

## Dependencies
- Affine analysis utils, Affine IR, affine utilities, Pass support, and generic transform pass declarations.

## Integration Points
- Registered by `registerTestAffineLoopUnswitchingPass()`.
- Grouped with other Affine test transformations in `MLIRAffineTransformsTestPasses`.

## Risks
- Unswitching changes control-flow structure and can affect dominance or symbol placement if utility preconditions are weakened.
- Tests must distinguish intentional no-op cases from missed invariant-condition detection.

## Test/Build Signals
Lit tests should observe affine.if movement or structural no-op behavior when invoking this pass.

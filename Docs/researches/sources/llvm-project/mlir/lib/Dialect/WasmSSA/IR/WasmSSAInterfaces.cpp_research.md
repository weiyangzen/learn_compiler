# Research: sources/llvm-project/mlir/lib/Dialect/WasmSSA/IR/WasmSSAInterfaces.cpp

## Purpose
This file implements WasmSSA dialect operation interfaces and shared verifier helpers. It enforces label branching rules, constant-expression initializer rules, and label target scoping.

## Important APIs/data structures
- Generated interface definitions are included from `WasmSSAInterfaces.cpp.inc`.
- `detail::verifyLabelBranchingOpInterface` validates branch target resolution through `LabelBranchingOpInterface`.
- `detail::verifyConstantExpressionInterface` walks initializer regions and accepts only `ReturnOp` or operations with `ConstantExprOpTrait`.
- `detail::verifyLabelLevelInterface` checks that label targets are in the same parent region or inside the operation region.
- `LabelBranchingOpInterface::getTargetOpFromBlock` resolves a break level to a `LabelLevelOpInterface` by walking parent label levels.

## Control Flow
Verifier helpers are invoked from generated interface hooks. Branch target resolution starts from the current block, repeatedly finds the parent op implementing `LabelLevelOpInterface`, and moves to its block until the requested break level is reached. Constant-expression verification walks the region and interrupts on the first illegal operation.

## Dependencies
The file depends on WasmSSA IR and interface headers, MLIR operation/visitor support, support utilities, and LLVM `LogicalResult`.

## Integration Points
WasmSSA ops that implement label or constant-expression interfaces rely on these helpers during verification. Branch-like ops and block/loop/if-like label-level ops must agree on `getBlock`, `getLabelTarget`, and exit-level semantics implemented in the op file.

## Risks
Incorrect break-level resolution can accept invalid control flow or reject valid nested WebAssembly constructs. Constant-expression verification is trait-based, so TableGen trait assignment must stay accurate. Region ownership checks must match MLIR nesting rules for ops with nested label regions.

## Test/build signals
Tests should verify nested `block`, `loop`, `if`, branch/return levels, valid global initializers, and rejection of non-constant initializer ops. Build signals include successful generation of WasmSSA interface `.inc` files.

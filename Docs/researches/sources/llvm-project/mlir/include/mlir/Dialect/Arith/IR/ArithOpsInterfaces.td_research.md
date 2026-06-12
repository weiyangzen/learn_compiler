# Research: sources/llvm-project/mlir/include/mlir/Dialect/Arith/IR/ArithOpsInterfaces.td

## Purpose
This TableGen file defines operation interfaces for common Arith flags and attributes. It standardizes how ops expose fast-math flags, integer overflow flags, non-negative flags, and rounding modes.

## Important APIs/Data Structures
The interfaces are `ArithFastMathInterface`, `ArithIntegerOverflowFlagsInterface`, `ArithNonNegFlagInterface`, and `ArithRoundingModeInterface`. Their methods include accessors for fastmath, overflow, `nuw`, `nsw`, `nonNeg`, setters for `nonNeg`, and static methods that define canonical attribute names.

## Control Flow
Generated interface methods dispatch to concrete operation APIs using default implementations. For example, overflow checks fetch `getOverflowFlagsAttr()` and test the bit enum, while `setNonNeg` either sets a `UnitAttr` or removes the attribute.

## Dependencies
The file includes `mlir/IR/OpBase.td` and depends conceptually on the attributes defined in `ArithBase.td`. Generated interface declarations are included by `Arith.h`.

## Integration Points
Operation definitions in `ArithOps.td` attach these interfaces to eligible ops. Passes and rewrite patterns can query interfaces instead of hard-coding individual op classes, which is important for fast-math-aware folding, overflow-sensitive transformations, and non-negative propagation.

## Risks
Default implementations assume concrete ops use exact attribute accessor names such as `getFastmathAttr`, `getOverflowFlagsAttr`, `getNonNegAttr`, and `getRoundingmodeAttr`. Renaming an op attribute without updating the interface contract would break generated code or silently detach transformations from flag semantics.

## Test/Build Signals
The `add_mlir_interface(ArithOpsInterfaces)` CMake rule must generate the interface headers. Tests should verify interface queries on representative ops, including default attribute names and behavior when flags are absent or present.

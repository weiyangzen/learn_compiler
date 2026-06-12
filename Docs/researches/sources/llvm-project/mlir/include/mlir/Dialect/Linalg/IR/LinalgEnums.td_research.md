# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgEnums.td

## Purpose
Defines enum attributes used by Linalg operations, especially elementwise operation kinds, type conversion kinds, iterator types, and Winograd convolution parameters.

## Important APIs/data structures
- `UnaryFn`, `BinaryFn`, and `TernaryFn` enumerate OpDSL elementwise function families.
- `JoinTwoI32EnumAttrCaseList` and `ConcatI32EnumAtrCaseList` combine enum case lists while offsetting values to avoid overlap.
- `ElementwiseKind` is a unified enum over unary, binary, and ternary cases.
- `ElementwiseCaseLimits` records boundary values between arity groups in `ElementwiseKind`.
- `ElementwiseArityGroup` classifies elementwise arity as unary, binary, or ternary.
- `TypeFn` enumerates signed and unsigned cast behavior.
- `WinogradConv2DFmr` enumerates supported minimal filtering configurations such as `F_2_3`, `F_4_3`, and `F_2_5`.

## Control flow
TableGen computes enum values at generation time. The concatenation helpers fold lists and offset later lists by the current accumulated size, producing a dense unified `ElementwiseKind` numbering.

## Dependencies
Includes `mlir/IR/EnumAttr.td`. `LinalgBase.td` wraps these enum definitions in dialect-specific `EnumAttr` declarations.

## Integration points
Generated enum declarations are included by `Linalg.h`. Elementwise category ops and Linalg utilities use these enums to represent OpDSL function choices and Winograd variants.

## Risks
Adding or reordering enum cases changes generated integer values and can affect textual IR, bytecode compatibility, or downstream switch logic. The helper class name `ConcatI32EnumAtrCaseList` has a spelling quirk that should be preserved unless all references are updated.

## Test/build signals
Successful generation of `LinalgOpsEnums.h.inc` and `.cpp.inc` validates TableGen syntax. Tests should cover enum assembly forms and utility conversions for Winograd F(m, r) values.

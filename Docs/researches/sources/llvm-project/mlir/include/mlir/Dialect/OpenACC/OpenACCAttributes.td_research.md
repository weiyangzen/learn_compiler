# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCAttributes.td

## Purpose
Defines a reusable native attribute trait for OpenACC attributes carrying variable information.

## Important APIs/data structures
The trait is `OpenACC_IsVariableInfoAttr`, mapped to C++ trait namespace `::mlir::acc::AttributeTrait` with trait name `IsVariableInfo`.

## Control flow
The file is declarative TableGen. Attributes that include this trait gain generated trait tagging for C++ type checks and constraints.

## Dependencies
Includes `mlir/IR/AttrTypeBase.td`.

## Integration points
Used by OpenACC or external dialect attributes that need to identify themselves as OpenACC variable-info attributes without hard-coding a specific attribute class.

## Risks
The trait only marks attributes; correctness depends on consumers consistently checking and interpreting the trait. The file does not define storage or verification for variable info itself.

## Test/build signals
TableGen generation and compilation of attributes using the trait are primary signals. Attribute trait tests should verify `IsVariableInfo` detection on intended attributes.

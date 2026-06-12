# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/PDLDialect.td

## Purpose
Defines the PDL dialect metadata and high-level documentation.

## Important APIs/Data Structures
`PDL_Dialect` sets name `pdl`, namespace `::mlir::pdl`, default type printer/parser support, and an extra dialect method `registerTypes()`. The description documents PDL as an MLIR representation of rewrite patterns.

## Control Flow
The TableGen definition is declarative. During dialect initialization, generated code and hand-written implementation use `registerTypes()` to add PDL types.

## Dependencies
Includes `mlir/IR/OpBase.td`.

## Integration Points
Referenced by `PDLTypes.td` and `PDLOps.td` as the dialect anchor. The generated dialect declaration is included by `PDL.h` and used by tools that parse `pdl` IR.

## Risks
The dialect name and namespace are stable contracts. Changing default printer/parser choices would affect textual type syntax. The documentation examples should remain aligned with operation definitions in `PDLOps.td`.

## Test/Build Signals
TableGen generation of dialect declarations is required. Parser tests for `pdl.pattern` and PDL type syntax confirm dialect registration and printer/parser behavior.

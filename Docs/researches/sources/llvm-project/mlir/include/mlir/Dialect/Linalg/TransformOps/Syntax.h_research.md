# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/Syntax.h

## Purpose
This header declares custom parser/printer helpers for compact type syntax used by Linalg transform operations.

## Important APIs/Data Structures
The main APIs are overloaded `parseSemiFunctionType` and `printSemiFunctionType`. They parse or print either a single argument type or a function-like argument/result type with a mandatory argument and optional result/results.

## Control Flow
Generated or hand-written assembly formats call these helpers from op parsers/printers. The syntax omits parentheses around a lone argument type when there are no results and avoids the trailing `-> ()` form, making transform op assembly shorter.

## Dependencies
The header depends on MLIR support declarations and forward-declares `OpAsmParser`, `OpAsmPrinter`, `Type`, `TypeRange`, and `Operation`.

## Integration Points
`LinalgMatchOps.td` and `LinalgTransformOps.td` use `custom<SemiFunctionType>` in assembly formats. These declarations provide the C++ hooks required by the generated parser/printer code.

## Risks
Parser/printer helpers affect textual IR stability. Ambiguities around optional results, one-result function types, and multiple-result syntax can break round trips. Any signature change must be synchronized with custom assembly references in TableGen.

## Test/Build Signals
Build verifies that generated parser/printer references resolve. Parser/printer round-trip tests should cover single argument only, one result, multiple results, and optional-result cases in both match and transform ops.

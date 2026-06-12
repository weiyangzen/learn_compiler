# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/TransformAttrs.td

## Purpose
Defines Transform dialect attributes and enum attributes used by Transform IR operations.

## Important APIs/Data Structures
`Transform_Attr` is the base class for Transform dialect attribute definitions. `FailurePropagationMode` has `Propagate` and `Suppress` cases. `MatchCmpIPredicateAttr` defines integer comparison predicates `eq`, `ne`, `lt`, `le`, `gt`, and `ge`. `ParamOperandAttr` is a Transform attribute with mnemonic `param_operand` that stores an `IntegerAttr` index.

## Control Flow
The file is declarative. TableGen emits enum declarations/definitions and attribute classes. Generated parsers/printers handle syntax such as `param_operand<index = ...>`.

## Dependencies
Includes MLIR enum attribute support and `TransformDialect.td` for the dialect definition.

## Integration Points
Generated attributes are included by `TransformAttrs.h` and used by Transform operations and matching utilities. `FailurePropagationMode` influences silenceable error handling in transform sequences. `ParamOperandAttr` lets operation attributes refer to parameter operands by index.

## Risks
Enum numeric values and mnemonics can become IR compatibility points. Changing them may break textual or bytecode round-tripping. `ParamOperandAttr` indexes must be validated by consuming ops to avoid invalid parameter references.

## Test/Build Signals
Signals include successful TableGen enum/attr generation, parser/printer roundtrip tests, and transform interpreter tests covering failure propagation and comparison predicates.

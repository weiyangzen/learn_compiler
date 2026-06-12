# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/IR/VectorAttributes.td

## Purpose
`VectorAttributes.td` defines enum attributes used by Vector dialect operations, especially reductions/contractions, iterator classification, and debug printing punctuation.

## Important APIs/Data Structures
`CombiningKind` is an `I32EnumAttr` with cases such as `ADD`, `MUL`, unsigned/signed min/max, floating min/max variants, and bitwise `AND`/`OR`/`XOR`. `Vector_CombiningKindAttr` wraps it as a Vector dialect enum attribute with `<...>` assembly format.

`Vector_IteratorType` defines Vector-local `parallel` and `reduction` iterator kinds, wrapped by `Vector_IteratorTypeEnum` and `Vector_IteratorTypeArrayAttr`. `PrintPunctuation` defines `no_punctuation`, `newline`, `comma`, `open`, and `close`, wrapped by `Vector_PrintPunctuation`.

## Control Flow
The file has no runtime control flow. TableGen emits enum C++ declarations, definitions, parser/printer hooks, and attribute classes. Operations in `VectorOps.td` reference these attributes in arguments and defaults.

## Dependencies
It includes `Vector.td` and `mlir/IR/EnumAttr.td`. It depends on Vector dialect metadata and MLIR enum-attribute TableGen infrastructure.

## Integration Points
`vector.contract`, `vector.reduction`, `vector.multi_reduction`, `vector.outerproduct`, and `vector.scan` use `CombiningKind`. `vector.contract` uses the iterator type array. `vector.print` uses punctuation attributes.

## Risks
Enum numeric values and assembly spellings are part of textual IR compatibility. Floating-point min/max variants distinguish IEEE-style semantics, so changing or reordering them can affect correctness and lowering.

## Test/Build Signals
Generated `VectorEnums.*.inc` and `VectorAttributes.*.inc` files must build. Parser/printer tests for reduction kinds, iterator arrays, and `vector.print` punctuation provide behavioral coverage.

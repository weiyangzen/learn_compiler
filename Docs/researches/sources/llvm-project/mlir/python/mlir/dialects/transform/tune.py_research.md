# Research: sources/llvm-project/mlir/python/mlir/dialects/transform/tune.py

## Purpose
This module provides Python-friendly constructors for transform tuning extension ops. It supports tunable knobs and named alternatives by converting Python literals into MLIR attributes and creating alternative regions.

## Important APIs/Data Structures
`KnobOp` creates a transform parameter with a name, option list, and optional selected value. `knob` is a convenience wrapper. `AlternativesOp` creates a configurable multi-region choice with optional static or parameter-selected region. `alternatives` is the matching wrapper.

## Control Flow
`KnobOp` converts string names to `StringAttr` and maps Python booleans, integers, floats, and strings into `BoolAttr`, signless i64 `IntegerAttr`, f64 `FloatAttr`, and `StringAttr`. Sequence options become an `ArrayAttr`. `AlternativesOp` converts `selected_region` into either an integer attribute or an operand handle, calls the generated superclass, and appends an empty block to every created region.

## Dependencies
The module depends on generated `_transform_tune_extension_ops_gen`, `mlir.ir` attribute/type classes, `_ods_common.get_op_result_or_value`, and `_ods_common._cext`.

## Integration Points
It integrates with transform scripts that need compile-time or runtime tuning choices. The generated regions from `AlternativesOp` are insertion points for alternative transform bodies.

## Risks
`selected=selected and map_to_attr(selected)` drops false-like selected values such as `False`, `0`, or empty strings instead of preserving them as valid selections. Region block creation assumes the generated operation creates the expected number of regions. Literal-to-attribute choices encode i64/f64 defaults that may not match all parameter result types.

## Test/Build Signals
No inline tests exist. Good signals are Python construction tests for false-like selections, alternatives with static and dynamic selection, and import/build checks for the tune extension.

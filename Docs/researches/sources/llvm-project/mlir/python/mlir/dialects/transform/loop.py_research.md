# Research: sources/llvm-project/mlir/python/mlir/dialects/transform/loop.py

## Purpose
This module specializes generated loop transform dialect Python ops. It improves constructor ergonomics for loop outlining, peeling, pipelining, and unrolling by converting common Python values into MLIR attributes or values.

## Important APIs/Data Structures
The replacement operation classes are `LoopOutlineOp`, `LoopPeelOp`, `LoopPipelineOp`, and `LoopUnrollOp`. Key data types include MLIR `Type`, `Operation`, `Value`, `StringAttr`, `BoolAttr`, `IntegerAttr`, and the `_ods_common.get_op_result_or_value` helper.

## Control Flow
Each constructor normalizes operation/value targets through `_get_op_result_or_value` before delegating to the generated superclass. `LoopOutlineOp` converts a Python string `func_name` to `StringAttr`. `LoopPeelOp` converts Python booleans to `BoolAttr`. `LoopPipelineOp` supplies default `iteration_interval=1` and `read_latency=10` when omitted. `LoopUnrollOp` forwards the factor after target normalization.

## Dependencies
The module depends on `_loop_transform_ops_gen`, its `_Dialect`, `mlir.ir`, and `_ods_common` conversion and registration helpers.

## Integration Points
It integrates with transform scripts that operate on SCF or affine loop handles and with generated binding replacement through `_ods_cext.register_operation(..., replace=True)`. The target normalization lets callers pass either op views or already-produced transform values.

## Risks
The default pipeline values encode policy in the Python layer; changes to native defaults must stay synchronized. Attribute conversion is shallow, so malformed strings or factors rely on generated/native verification for final diagnostics.

## Test/Build Signals
No direct test markers are present. Coverage should come from Python transform dialect tests that instantiate these ops and compare printed IR, plus binding import/build checks for generated loop transform ops.

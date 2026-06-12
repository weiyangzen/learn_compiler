# Research: sources/llvm-project/mlir/test/lib/Transforms/TestControlFlowSink.cpp

## Purpose
Implements an example control-flow sinking pass for testing `controlFlowSink` utilities.

## Important APIs/Data Structures
Uses `DominanceInfo`, `controlFlowSink`, callbacks over `Operation *` and `Region *`, and operation movement/attribute mutation.
Local definitions observed: `TestControlFlowSinkPass`.

## Control Flow
The pass finds `test.sink_target` ops, collects their regions, and asks the utility to move `test.sink_me` operations into region 0. Moved ops are inserted at the start of the target entry block and annotated with `was_sunk`.

## Dependencies
Depends on Func dialect ops, dominance analysis, pass support, and control-flow sink utilities.
Includes/imports observed: `mlir/Dialect/Func/IR/FuncOps.h`; `mlir/IR/Dominance.h`; `mlir/Pass/Pass.h`; `mlir/Transforms/ControlFlowSinkUtils.h`.

## Integration Points
Registered as `test-control-flow-sink` and used by transform tests with test dialect operations named by convention.

## Risks
String-matched operation names and region-number assumptions make this intentionally narrow.

## Test/Build Signals
Expected test signal is a moved `test.sink_me` carrying `was_sunk = 0`.

Source length: 67 lines.

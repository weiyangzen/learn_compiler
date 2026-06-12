# Research: sources/llvm-project/mlir/test/python/dialects/transform_tune_ext.py

## Purpose

`transform_tune_ext.py` tests tuning-oriented transform extension ops for declaring knobs and alternatives.

## Important APIs/Data Structures

Important APIs are `tune.KnobOp`, `tune.AlternativesOp`, transform params, `debug.EmitParamAsRemarkOp`, attributes for alternative names/weights, and sequence builders.

## Control Flow

The runner creates a transform sequence target. `testKnobOp` creates a tunable parameter and emits it as a remark. `testAlternativesOp` builds a transform alternatives region with named alternatives and nested transform/debug operations.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and transform extension modules `tune` and `debug`.

## Integration Points

The file checks that Python scripts can emit autotuning/tuning transform IR and can combine it with debug transform ops.

## Risks

Tuning constructs are region- and attribute-heavy; alternative names, weights, yielded handles, and parameter types must remain synchronized. Execution of the tuning choice is not tested.

## Test/Build Signals

FileCheck labels validate printed `transform.tune.knob` and `transform.tune.alternatives` constructs.

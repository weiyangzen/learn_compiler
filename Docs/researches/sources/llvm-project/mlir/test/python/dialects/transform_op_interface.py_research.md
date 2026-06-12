# Research: sources/llvm-project/mlir/test/python/dialects/transform_op_interface.py

## Purpose

`transform_op_interface.py` is a deep integration test for defining Python transform dialect operations that implement `TransformOpInterface`, attach memory-effect models, manipulate handles/params/values, and run through the transform interpreter.

## Important APIs/Data Structures

Key structures are the custom `MyTransform` dialect, `MemoryEffectsOpInterfaceFallbackModel`, custom ops `GetNamedAttributeOp`, `PrintParamOp`, `OneOpInOneOpOut`, `OpValParamInParamOpValOut`, and `OpsParamsInValuesParamOut`. It uses `DiagnosedSilenceableFailure`, `TransformResults`, `TransformState`, interpreter APIs, rewriter replacement, `MergeHandlesOp`, `GetResultOp`, `GetDefiningOp`, `SplitHandleOp`, and param constants.

## Control Flow

`run` loads the custom dialect, attaches interface implementations, emits a payload function, builds a schedule with `transform.with_named_sequence`, applies the named sequence to the payload, and prints results. Tests progressively validate one-op-in/out forwarding, rewriter replacement of arithmetic constants, mixed op/value/param inputs and outputs, handle splitting, and computed param output.

## Dependencies

Dependencies are `typing.Sequence`, `contextlib.contextmanager`, `mlir.ir`, dialects `index`, `transform`, `func`, `arith`, `ext`, structured transform matching, and the transform interpreter.

## Integration Points

This file proves that Python-defined operations can participate in the C++ transform interpreter through fallback interface models. It also integrates Python rewrite callbacks with MLIR payload mutation.

## Risks

The surface is complex: custom op schema, interface attachment, memory effects, handle consumption, parameter typing, and rewriter use must all agree. Diagnostics can be silenceable failures, so tests need to catch both wrong output and missing diagnostics.

## Test/Build Signals

The run captures stdout/stderr and uses FileCheck to verify interpreter prints, payload mutations, handle outputs, and parameter values.

# Research: sources/llvm-project/mlir/test/python/dialects/transform_tensor_ext.py

## Purpose

`transform_tensor_ext.py` validates tensor transform extension builders, specifically making tensor operations loop independent. It focuses on the Python binding shape of the tensor transform extension rather than on execution of the transform.

## Important APIs/Data Structures

It uses `tensor.MakeLoopIndependentOp`, `transform.SequenceOp`, `transform.AnyOpType`, `transform.OperationType`, and standard transform yield handling. The shared runner provides the MLIR `Context`, `Location.unknown()`, module insertion point, propagation failure mode, target handle, and final `transform.YieldOp`.

## Control Flow

The runner creates a sequence target and each test emits compact or explicitly typed loop-independent tensor transform operations. `testMakeLoopIndependentOpCompact` checks the convenience constructor form, while `testMakeLoopIndependentOpTyped` checks the path where result operation type information is supplied explicitly.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and `mlir.dialects.transform.tensor`.

## Integration Points

The file verifies that tensor-specific transform extension ops are exposed to Python and compose with the transform dialect sequence wrapper. This is the integration point used by Python-authored transform scripts that need to request tensor IR rewrites before later lowering or scheduling steps.

## Risks

Coverage checks construction and printing only. Result type inference and explicit result type overloads are the main regression points. Because no payload IR is interpreted, semantic issues in loop-independence analysis would need separate transform interpreter or pass tests.

## Test/Build Signals

FileCheck validates compact and typed `transform.tensor.*` operation forms.

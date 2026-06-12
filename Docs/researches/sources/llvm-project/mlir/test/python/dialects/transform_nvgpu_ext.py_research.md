# Research: sources/llvm-project/mlir/test/python/dialects/transform_nvgpu_ext.py

## Purpose

`transform_nvgpu_ext.py` smoke-tests NVGPU transform extension construction. Its role is to make sure the Python package exposes the NVGPU transform extension module and that an NVGPU transform operation can be inserted into a normal transform sequence without custom setup.

## Important APIs/Data Structures

It uses `nvgpu.CreateAsyncGroupsOp` inside a `transform.SequenceOp` with standard transform handle types. The helper `run` supplies `Context`, `Location.unknown()`, `Module.create()`, `InsertionPoint`, `transform.FailurePropagationMode.Propagate`, `transform.AnyOpType.get()`, and `transform.YieldOp`. The sequence body target is the only handle passed to the test body.

## Control Flow

The `run` helper creates a module and transform sequence, then `testCreateAsyncGroups` emits the NVGPU transform op and yields. Printing the module is the only execution step; the test is validating parser/printer-visible IR construction rather than applying the transform to a payload module.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and `mlir.dialects.transform.nvgpu`.

## Integration Points

The file verifies the NVGPU transform extension is registered and importable from Python transform scripts. It also confirms that the extension follows the same transform-sequence integration pattern as the larger GPU, memref, and structured transform extension tests in this directory.

## Risks

Coverage is narrow and checks only construction/printing. Any execution-time behavior of async group creation is not validated here. Because the test has a single operation, it will catch module registration, class name, constructor signature, and assembly-format regressions, but it will not catch semantic failures in NVGPU async group rewriting.

## Test/Build Signals

FileCheck validates the emitted NVGPU transform op under the `%PYTHON` lit run.

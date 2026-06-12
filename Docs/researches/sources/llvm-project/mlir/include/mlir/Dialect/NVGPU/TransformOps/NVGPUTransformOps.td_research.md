# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/TransformOps/NVGPUTransformOps.td

## Purpose
Defines transform dialect operations for NVGPU-specific lowering and optimization workflows.

## Important APIs/data structures
Operations include `apply_conversion_patterns.nvgpu.nvgpu_to_nvvm`, `transform.nvgpu.create_async_groups`, `transform.nvgpu.pipeline_shared_memory_copies`, `transform.nvgpu.rewrite_matmul_as_mma_sync`, and `transform.nvgpu.rewrite_copy_as_tma`.

## Control flow
The conversion-pattern op contributes NVGPU-to-NVVM conversion patterns requiring an LLVM type converter. Other ops use `TransformOpInterface` and `TransformEachOpTrait` or functional transform traits to mutate payload IR and return updated handles or status.

## Dependencies
Includes transform attributes, dialect, interfaces, types, and side-effect interfaces.

## Integration points
These ops connect transform IR to NVGPU transform utilities and payload operations from SCF and Linalg. They are used to form GPU lowering pipelines that introduce async copies, software pipelines, MMA ops, and TMA operations.

## Risks
Software pipelining requires user-proven independence and sufficient shared memory. Failure-propagation mode changes whether precondition failures are reported or suppressed. Rewrites to MMA/TMA are architecture- and shape-sensitive.

## Test/build signals
TableGen generation, transform parser/printer tests, transform interpreter tests, and end-to-end GPU lowering tests are important signals.

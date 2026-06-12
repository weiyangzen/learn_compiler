# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Pipelines/Passes.h

## Purpose
Declares high-level GPU lowering pipeline options and registration/build entry points for NVVM, ROCDL, and XeVM target pipelines.

## Important APIs/data structures
`GPUToNVVMPipelineOptions`, `GPUToROCDLPipelineOptions`, and `GPUToXeVMPipelineOptions` derive from `PassPipelineOptions`. They expose index width, target triples/chips/features, binary format, command options, optimization level, bare-pointer convention choices, and target-specific controls such as AMD wave mode or XeVM unsupported floating types.

## Control flow
Clients construct an `OpPassManager`, fill options, and call `buildLowerToNVVMPassPipeline`, `buildLowerToROCDLPassPipeline`, or `buildLowerToXeVMPassPipeline`. Separate registration functions expose those pipelines to MLIR pass pipeline parsing.

## Dependencies
Includes `mlir/Pass/PassOptions.h` and relies on `OpPassManager` declarations from pass infrastructure. Option parsing uses LLVM command-line descriptions.

## Integration points
These declarations sit above individual passes in `Transforms/Passes.h` and target attachment/binary passes in `Passes.td`. Tools such as `mlir-opt` use registration functions to make named pipelines available.

## Risks
Default chips, ABI versions, and binary formats are target-sensitive. Bare pointer convention warnings show existing layering constraints. XeVM type-emulation options must match downstream conversion legality.

## Test/build signals
Build should validate option types and pipeline function definitions. Pipeline tests should verify option parsing and expected pass ordering for NVVM, ROCDL, and XeVM lowering.

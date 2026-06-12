# Research: sources/llvm-project/mlir/test/lib/Pass/TestConvertToSPIRVPass.cpp

## Purpose
This file implements a test-only SPIR-V conversion pass that wires together production conversion patterns and optional GPU module cloning for Vulkan/WebGPU-style runner tests.

## Important APIs/Data Structures
- `TestConvertToSPIRVPass` is a generic `OperationPass<>` registered as `test-convert-to-spirv`.
- Options include `run-signature-conversion`, `run-vector-unrolling`, `convert-gpu-modules`, and `nest-in-gpu-module`.
- Helpers include `mapToMemRef` and `populateConvertToSPIRVPatterns`.
- It uses `spirv::TargetEnvAttr`, `SPIRVConversionTarget`, `SPIRVTypeConverter`, `ScfToSPIRVContext`, and dialect conversion APIs.

## Control Flow
The pass optionally unrolls vectors in signatures and function bodies. In generic mode it looks up the target environment, maps memref memory spaces, populates conversion patterns for arithmetic, builtin/func, GPU, index, memref, vector, SCF, and UB, then applies partial conversion. In GPU module mode it clones each `gpu.module`, optionally nests the clone, and applies full SPIR-V conversion to each clone independently.

## Dependencies
The file depends on Arith, Func, GPU, Index, MemRef, SCF, UB, Vector-to-SPIR-V conversions, Arith transforms, GPU dialect, SPIR-V attributes/conversion, vector transforms, dialect conversion, frozen patterns, and pass infrastructure.

## Integration Points
`registerTestConvertToSPIRVPass()` registers the command-line pass, and `createTestConvertToSPIRVPass` is used by the Vulkan runner test pipeline.

## Risks
Conversion legality depends on the target environment and memory-space mapping. Cloning GPU modules preserves originals for launches but can duplicate symbols if nesting/placement assumptions change. Full conversion of cloned modules can fail when unsupported ops remain.

## Test/Build Signals
Signals include successful partial/full conversion to SPIR-V, pass failure on unroll or conversion errors, and runner pipelines consuming the factory function without missing symbols.

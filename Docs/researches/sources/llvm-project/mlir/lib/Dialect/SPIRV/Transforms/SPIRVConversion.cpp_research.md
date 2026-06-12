# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/SPIRVConversion.cpp

## Purpose
This file implements shared SPIR-V lowering utilities: type conversion, conversion target legality, builtin/global helper insertion, memory indexing helpers, push constant access, function conversion, and vector unrolling support.

## Important APIs/data structures
Central APIs include `SPIRVTypeConverter`, `SPIRVConversionTarget`, `getBuiltinVariableValue`, `getPushConstantValue`, `linearizeIndex`, `getVulkanElementPtr`, `getOpenCLElementPtr`, `getElementPtr`, `getComputeVectorSize`, `getNativeVectorShape`, `unrollVectorsInSignatures`, `unrollVectorsInFuncBodies`, `populateBuiltinFuncToSPIRVPatterns`, `populateFuncOpVectorRewritePatterns`, and `populateReturnOpVectorRewritePatterns`. Local helpers convert scalar, vector, complex, tensor, memref, bool, sub-byte integer, and 8-bit float types.

## Control flow
Type conversion checks target environment extension/capability requirements and optionally widens or emulates unsupported scalar forms. Memrefs require a SPIR-V storage-class memory space and lower to arrays, runtime arrays, pointers, structs, or sampled images depending on shape, target, and storage class. Function patterns convert `func.func` to `spirv.func` or unroll illegal vectors in signatures/returns. Element pointer helpers linearize static memref indices differently for Vulkan struct-wrapped storage and OpenCL pointer access. The conversion target validates op min/max versions, extension/capability interfaces, and SPIR-V type legality.

## Dependencies
The file depends on arith, func, vector dialects/transforms, SPIR-V dialect ops/types/target helpers, dialect conversion, greedy rewriting, indexing utilities, and LLVM debug/math utilities.

## Integration points
Most SPIR-V conversion passes use this file for type legality and helper ops. ABI lowering uses `SPIRVTypeConverter`; memory op conversions use element pointer helpers; VCE and target env logic must match this file's legality checks.

## Risks
Dynamic shapes, zero-element memrefs, some complex emulation, non-8-bit bool storage, and many pointer/addressing cases are intentionally unsupported. Image lowering is limited to sampled image style. Function vector unrolling uses placeholder constants and relies on cleanup. Type conversion behavior is highly target-env-sensitive.

## Test/build signals
Tests should cover target capability acceptance/rejection, scalar widening, sub-byte packing, 8-bit float emulation, static/dynamic memref lowering for Vulkan and Kernel targets, image memrefs, builtin variable reuse, push constant access, vector signature/body unrolling, and conversion-target legality diagnostics.

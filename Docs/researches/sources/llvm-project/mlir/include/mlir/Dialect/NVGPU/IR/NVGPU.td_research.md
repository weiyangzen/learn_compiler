# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/IR/NVGPU.td

## Purpose
Defines the NVGPU dialect metadata and dialect-level enum attributes used by Tensor Memory Access and reciprocal operations.

## Important APIs/data structures
`NVGPU_Dialect` names the dialect `nvgpu`, uses namespace `::mlir::nvgpu`, depends on `NVVM::NVVMDialect`, and declares shared/global memory address-space helpers and constants. Enum attributes include tensor-map swizzle, L2 promotion, out-of-bounds behavior, interleave mode, and reciprocal rounding mode.

## Control flow
The file is declarative. Generated enum and attribute code provides parsing, printing, storage, and C++ accessors used by NVGPU operations and types.

## Dependencies
Includes NVVM dialect TableGen definitions, inference and side-effect interfaces, attr/type base definitions, op base definitions, and enum attribute support.

## Integration points
`NVGPUTypes.td` and `NVGPUOps.td` include this file. The generated enum/attr definitions are included by `NVGPUDialect.h` and used by TMA descriptor types and `nvgpu.rcp`.

## Risks
Address-space constants must match NVVM and GPU memory-space conventions. Enum spelling and numeric values must remain compatible with printer/parser formats and lowering expectations.

## Test/build signals
TableGen enum/attribute generation and dialect parser/printer tests are key. Lowering tests to NVVM should confirm address-space helper assumptions and attribute mappings.

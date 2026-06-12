# Research: sources/llvm-project/mlir/lib/Target/LLVM/ROCDL/Utils.cpp

## Purpose
Extracts AMDGPU kernel metadata from ROCDL-generated ELF data and converts it into GPU kernel metadata attributes.

## Important APIs/data structures
`getAMDHSAKernelsELFMetadata` and `getKernelMetadata`.

## Control Flow
The ELF buffer is passed to LLVM offloading metadata extraction. Per-kernel resource fields are converted to named MLIR attributes, then `getKernelMetadata` walks LLVM functions marked with `rocdl.kernel` and builds a `gpu::KernelTableAttr`.

## Dependencies
Depends on GPU dialect attributes, LLVM offloading AMDGPU metadata utilities, LLVM string maps, and `LLVM::LLVMFuncOp` from the LLVM dialect.

## Integration Points
Used by ROCDL target object creation to attach kernel tables when higher-than-binary compilation targets are normalized to binary object attrs.

## Risks
Malformed or unsupported ELF metadata returns `nullopt`, so kernel attrs may be produced without detailed resource dictionaries. Function names must match metadata keys for lookup to succeed.

## Test/build signals
Tests should include HSACO/ELF data with metadata, missing metadata, and multiple `rocdl.kernel` functions to verify table construction and attribute names.

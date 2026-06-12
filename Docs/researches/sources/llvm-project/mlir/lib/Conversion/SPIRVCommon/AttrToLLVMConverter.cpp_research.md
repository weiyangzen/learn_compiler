# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVCommon/AttrToLLVMConverter.cpp

## Purpose
This file converts SPIR-V storage-class attributes into LLVM address spaces for a selected SPIR-V client API.

## Important APIs/data structures
The public API is `storageClassToAddressSpace(spirv::ClientAPI, spirv::StorageClass)`. The private helper `storageClassToOCLAddressSpace` maps OpenCL storage classes to numeric LLVM address spaces. `defaultAddressSpace` is zero.

## Control Flow
The public function switches on client API. For OpenCL it dispatches to the OpenCL-specific mapping; otherwise it returns the default address space. The OpenCL helper maps Function, CrossWorkgroup/Input, UniformConstant, Workgroup, Generic, DeviceOnlyINTEL, and HostOnlyINTEL explicitly.

## Dependencies
The implementation depends on SPIR-V enum definitions from the corresponding header and does not depend on dialect conversion infrastructure directly.

## Integration Points
`SPIRVToLLVM.cpp` uses this converter when lowering `spirv::PointerType` to `LLVM::LLVMPointerType`, preserving OpenCL storage-class address spaces where supported.

## Risks
Only OpenCL is explicitly mapped. Other clients silently use address space zero, and the SPIR-V-to-LLVM pass separately warns for unsupported client mappings. Unrecognized storage classes also collapse to zero.

## Test/build signals
Unit or pass tests should verify OpenCL address-space mappings for globals, function pointers, workgroup memory, generic pointers, and Intel host/device classes. Build depends on SPIR-V enum generation.

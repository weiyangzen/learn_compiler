# Research: sources/llvm-project/mlir/lib/Target/LLVM/NVVM/Target.cpp

## Purpose
Implements NVVM GPU target-attribute serialization for `#nvvm.target`, including LLVM IR, PTX assembly, CUBIN, and fatbinary outputs.

## Important APIs/data structures
`NVVMTargetAttrImpl`, `registerNVVMTargetInterfaceExternalModels`, `getCUDAToolkitPath`, `SerializeGPUModuleBase`, `NVPTXSerializer`, `compileToBinary`, optional `compileToBinaryNVPTX`, and `createObject`.

## Control Flow
Registration attaches a GPU target interface to `NVVMTargetAttr`. Serialization validates a `gpu.module`, initializes NVPTX once, translates through `ModuleToObject`, links libdevice and requested libraries, emits LLVM IR for offload, PTX for assembly, or invokes `ptxas`/`fatbinary` or static NVPTX compiler libraries for binary/fatbin output.

## Dependencies
Depends on the GPU dialect compilation interfaces, NVVM/LLVM/GPU LLVMIR translations, CUDA toolkit paths, optional embedded libdevice, optional `nvptxcompiler_static` and `nvfatbin_static`, and LLVM NVPTX backend availability.

## Integration Points
Produces `gpu::SerializedObject` and later `gpu::ObjectAttr` consumed by GPU binary/offloading flows. Compiler timings and optional ISA compiler logs are returned as object metadata.

## Risks
Many paths are environment and build-option sensitive: CUDA discovery, libdevice availability, `ptxas`/`fatbinary` executables, static compiler libraries, and `LLVM_HAS_NVPTX_TARGET`. Temporary file handling and command-option forwarding are also critical.

## Test/build signals
Build/configure should cover embedded and filesystem libdevice modes plus optional NVPTX compiler mode. Runtime tests should cover offload, assembly, binary, fatbin, missing toolkit/tool diagnostics, compiler log metadata, and unavailable NVPTX backend errors.

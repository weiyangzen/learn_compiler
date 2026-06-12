# Research: sources/llvm-project/mlir/lib/Target/LLVM/XeVM/Target.cpp

## Purpose
Implements XeVM GPU target-attribute serialization for Intel GPU paths, currently through SPIR-V triples and optional native binary compilation with `ocloc`.

## Important APIs/data structures
`XeVMTargetAttrImpl`, `registerXeVMTargetInterfaceExternalModels`, `SerializeGPUModuleBase`, `compileToBinaryViaLibocloc`, `compileToBinaryViaOclocTool`, `compileToBinary`, `findTool`, `SPIRVSerializer`, and `createObject`.

## Control Flow
Serialization validates `gpu.module`, supports `spirv` target triples, marks kernel functions with subgroup size 16, translates MLIR to LLVM IR, links optional bitcode, emits LLVM IR for offload, converts LLVM to SPIR-V binary for assembly, or invokes in-process/external `ocloc` to produce native Intel GPU binaries.

## Dependencies
Depends on GPU, XeVM, LLVMIR, and XeVM LLVMIR translations, LLVM SPIR-V backend availability, optional libocloc compile-time linkage, external `ocloc` fallback, and target options command strings.

## Integration Points
Registers `XeVMTargetAttr` as a GPU target attribute and returns `gpu::SerializedObject`/`gpu::ObjectAttr` for downstream GPU binary handling.

## Risks
Only triples starting with `spirv` are accepted. SPIR-V backend and ocloc availability are build/environment sensitive. Command option quoting and output-name assumptions are important for both libocloc and process-based compilation.

## Test/build signals
Build tests need SPIR-V-enabled and disabled configurations, plus ocloc-available and unavailable configurations. Runtime tests should cover offload, assembly, native binary, unsupported triple, missing ocloc, and SPIR-V translation failure diagnostics.

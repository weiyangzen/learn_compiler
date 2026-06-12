# Research: sources/llvm-project/mlir/unittests/Target/LLVM/SerializeNVVMTarget.cpp

## Purpose
`SerializeNVVMTarget.cpp` tests NVVM GPU target serialization from MLIR GPU/NVVM modules to LLVM bitcode, PTX assembly, binary output, callbacks, and linked LLVM IR resources.

## Important APIs and Data Structures
`NVVM::NVVMTargetAttr`, `gpu::TargetAttrInterface`, `gpu::TargetOptions`, `gpu::SerializedObject`, `gpu::GPUModuleOp`, NVVM/GPU/LLVM dialect translation registration, LLVM bitcode reader/writer, and `ptxas` discovery.

## Control Flow
The fixture registers required dialect translations and NVVM target external models. Tests parse a GPU module, create an NVVM target attribute, serialize each GPU module with offload, assembly, or binary compilation targets, and inspect the produced object. Callback tests capture initial, linked, optimized LLVM IR and ISA strings. The resource-linking test builds LLVM bitcode for a helper function, passes it as a dense resource attribute, and verifies the linked IR contains the function body.

## Dependencies
Depends on NVPTX target availability for enabled tests, optional `ptxas` for binary serialization, MLIR GPU/NVVM/LLVM translations, LLVM bitcode and IR reader support, process PATH lookup, and GoogleMock.

## Integration Points
This file validates the NVVM backend path used by GPU lowering pipelines targeting NVIDIA devices.

## Risks
Tests are sensitive to target build configuration and external tools. Serialization must not confuse LLVM bitcode, PTX text, and binary outputs; callbacks must fire at the correct pipeline stages.

## Test and Build Signals
NVPTX-enabled builds should pass `MLIRTargetLLVMNVVM.*`; without NVPTX tests are disabled, and without `ptxas` the binary test is skipped.

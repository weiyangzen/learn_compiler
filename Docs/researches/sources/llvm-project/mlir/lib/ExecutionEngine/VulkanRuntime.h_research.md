# Research: sources/llvm-project/mlir/lib/ExecutionEngine/VulkanRuntime.h

## Purpose
This header declares the Vulkan runtime interface used to run SPIR-V compute shaders from MLIR execution-engine support code. It defines the resource descriptors, storage-class mapping types, and `VulkanRuntime` lifecycle API.

## Important APIs/data structures
Important structs are `VulkanDeviceMemoryBuffer`, `VulkanHostMemoryBuffer`, `NumWorkGroups`, and `DescriptorSetInfo`. Type aliases model descriptor-set and binding maps: `ResourceData` maps host buffers, and `ResourceStorageClassBindingMap` maps storage classes. `SPIRVStorageClass` mirrors the needed SPIR-V storage class values. `VulkanRuntime` exposes setter methods, `initRuntime`, `run`, `updateHostMemoryBuffers`, and `destroy`, with private helpers for Vulkan object creation and resource copying.

## Control Flow
The header documents the intended sequence: configure resource data, shader bytes, workgroup counts, storage classes, and entry point; call `initRuntime`; call `run`; copy results through `updateHostMemoryBuffers`; then call `destroy`. Private state tracks all Vulkan handles and memory contexts needed by that sequence.

## Dependencies
The header depends on `mlir/Support/LLVM.h` for `LogicalResult` support and `<vulkan/vulkan.h>` for Vulkan handles, flags, descriptors, and command types. It also uses STL `unordered_map` and `vector`.

## Integration Points
`VulkanRuntime.cpp` implements this class, and `VulkanRuntimeWrappers.cpp` owns instances through `VulkanRuntimeManager`. MLIR GPU/Vulkan runner code supplies the resource maps and shader module data through the C wrapper layer.

## Risks
The header uses `using namespace mlir;` at global scope, which can leak names to includers. The duplicated `SPIRVStorageClass` enum must stay numerically consistent with SPIR-V definitions used by lowering. Public setters accept borrowed shader and entry-point pointers, so caller lifetime must cover runtime execution.

## Test/build signals
Compilation against Vulkan and MLIR support headers is the primary build signal. API-level tests should ensure the wrapper can include the header, instantiate `VulkanRuntime`, configure storage-buffer resources, and run the documented lifecycle without unresolved symbols or type mismatches.

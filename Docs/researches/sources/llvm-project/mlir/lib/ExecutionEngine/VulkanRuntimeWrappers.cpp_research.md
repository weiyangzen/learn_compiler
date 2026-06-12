# Research: sources/llvm-project/mlir/lib/ExecutionEngine/VulkanRuntimeWrappers.cpp

## Purpose
This file implements the C-linkage MLIR GPU runtime ABI for Vulkan by wrapping `VulkanRuntime`. It stores loaded SPIR-V blobs, maps kernel launch parameters to Vulkan descriptor resources, and invokes the runtime synchronously.

## Important APIs/data structures
Exported symbols include `mgpuStreamCreate`, `mgpuStreamDestroy`, `mgpuStreamSynchronize`, `mgpuModuleLoad`, `mgpuModuleUnload`, `mgpuModuleGetFunction`, `mgpuLaunchKernel`, and fill helpers for 1D/2D/3D float memrefs. Internal `VulkanModule` owns the shader blob and `VulkanFunction` objects. `VulkanRuntimeManager` serializes access to a `VulkanRuntime` with a mutex. `MemRefDescriptor<T,N>` models ranked memref buffers for fill helpers.

## Control Flow
Module loading copies the incoming SPIR-V bytes into `VulkanModule`. Function lookup creates a lightweight `VulkanFunction` carrying the module pointer and entry-point name. Kernel launch expects parameters in pointer/size pairs, converts each pair into a descriptor-set-zero binding, sets workgroup counts from grid dimensions, sets shader bytes and entry point from the function, and runs `initRuntime`, `run`, `updateHostMemoryBuffers`, and `destroy` under the manager lock.

## Dependencies
The wrapper depends on `VulkanRuntime.h`, STL mutex/string/vector/numeric helpers, and platform visibility attributes. It relies on the GPU-to-LLVM lowering convention documented in the launch comments: `kernelBarePtrCallConv` plus `kernelIntersperseSizeCallConv`.

## Integration Points
MLIR runner binaries load these exported `mgpu*` symbols when executing SPIR-V compute kernels via Vulkan. The wrapper is the adapter between generic MLIR GPU runtime calls and the more structured `VulkanRuntime` C++ API. The fill helpers are test utilities for initializing Vulkan resources.

## Risks
`mgpuLaunchKernel` aborts if the argument count is not an even pointer/size sequence. All resources are assigned to descriptor set 0 with monotonically increasing bindings, so shaders expecting other descriptor layouts need additional metadata. `mgpuStreamSynchronize` is a no-op because launches are synchronous. Fill helpers use `allocated` and contiguous sizes without considering offset or strides.

## Test/build signals
Tests should confirm symbol export, module blob ownership beyond the caller buffer lifetime, function lookup, packed memref pointer/size launch conventions, descriptor binding order, synchronous result update, and fill helper behavior for contiguous float memrefs. Build success requires Vulkan runtime objects and wrapper visibility definitions to link together.

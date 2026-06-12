# Research: sources/llvm-project/offload/include/Shared/APITypes.h

## Purpose
This header defines ABI structures shared between user code, libomptarget, target-dependent plugins, and liboffload-style components.

## Important APIs and Data Structures
Key structures include `__tgt_device_image`, `__tgt_device_info`, `__tgt_bin_desc`, `__tgt_target_table`, `__tgt_device_binary`, `__tgt_async_info`, `KernelArgsTy`, `KernelLaunchParamsTy`, `KernelReplayOutcomeTy`, and `KernelExtraArgsTy`. `KernelArgsTy` has explicit size assertions for ABI stability.

## Control Flow
There is no algorithmic control flow. The structs carry image metadata, device handles, async queues, associated allocations, kernel launch environments, launch arguments, and replay outputs across runtime/plugin boundaries.

## Dependencies
It depends on `Shared/Environment.h`, LLVM `SmallString`, `SmallVector`, frontend offloading utilities, mutex support, and C/C++ ABI layout compatibility.

## Integration Points
`omptarget.h`, `DeviceImage.h`, plugin interfaces, and record/replay code consume these types. Compiler-generated descriptors and runtime launch paths depend on their exact layout.

## Risks
ABI drift is the major risk. The static assertions protect `KernelArgsTy`, but other structs also cross shared-library and compiler/runtime boundaries. `__tgt_async_info` embeds a mutex and LLVM vector, so it is C-compatible only by convention within this C++ runtime boundary.

## Test and Build Signals
Successful offload image registration, async data movement, kernel launch, and replay tests validate these types. ABI-sensitive compile failures can arise if struct size assertions change.

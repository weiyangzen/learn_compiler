# Research: sources/llvm-project/offload/libomptarget/KernelLanguage/API.cpp

## Purpose
This file implements CUDA/HIP-style kernel language entry points used by Clang-generated code to push/pop launch configuration and launch kernels through libomptarget.

## Important APIs/Data Structures
Local `dim3` stores x/y/z launch dimensions. `__omp_kernel_t` stores grid size, block size, dynamic shared memory, and stream. `__current_kernel` is threadprivate. Exported C functions include `__llvmPushCallConfiguration`, `__llvmPopCallConfiguration`, and `llvmLaunchKernel`.

## Control Flow
Push stores the launch configuration in thread-local OpenMP storage. Pop copies the stored configuration back to caller-provided pointers. `llvmLaunchKernel` constructs a `KernelArgsTy`, fills dynamic shared memory, grid dimensions, block dimensions, argument pointers, and CUDA-mode flag, then calls `__tgt_target_kernel` for device 0 using the function pointer as the host entry.

## Dependencies
The file depends on `Shared/APITypes.h` for `KernelArgsTy` and declares the libomptarget `__tgt_target_kernel` entry point implemented in `interface.cpp`.

## Integration Points
It bridges Clang CUDA/HIP codegen naming conventions to libomptarget's generic kernel launch ABI. The resulting `KernelArgsTy` flows into `targetKernel` in `interface.cpp`, then through mapping and device launch paths.

## Risks
The file notes that names and push/pop mechanics are retained for Clang compatibility. `llvmLaunchKernel` hardcodes `DeviceId` to 0 and passes only `gridDim.x`/`blockDim.x` as legacy team/thread arguments, relying on `KernelArgsTy` for full dimensions. Stream is stored in push/pop but not propagated by `llvmLaunchKernel`.

## Test/Build Signals
Build signal is successful linkage against `__tgt_target_kernel`. Tests should exercise push/pop round-tripping, threadprivate isolation, multidimensional grid/block launch arguments, dynamic shared memory propagation, and CUDA/HIP codegen compatibility.

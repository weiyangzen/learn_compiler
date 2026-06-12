# Research: sources/llvm-project/offload/unittests/Conformance/device_code/KernelRunner.hpp

## Purpose
Shared device-kernel body template that maps GPU thread/block IDs to a linear element index and invokes a math function over input buffers.

## Important APIs/data structures
Defines `kernels::runKernelBody<Func, OutType, InTypes...>` using `__gpu_num_threads_x`, `__gpu_block_id_x`, and `__gpu_thread_id_x` from GPU intrinsics.

## Control flow
Each generated/provider kernel passes its input pointers, output pointer, and element count; the helper computes an index and writes `Out[Index] = Func(Ins[Index]...)` when in range.

## Dependencies
Depends on the MathTest support library, liboffload public API, LLVM support libraries, provider device binaries, and configured GPU backends where applicable.

## Integration points
Integrated as provider device code consumed by host-side math conformance executables through generated backend-specific binaries.

## Risks
Assumes one-dimensional launches and contiguous buffers. Any mismatch with host launch size in `GpuMathTest` can skip elements or read out of bounds.

## Test/build signals
Compiled into all provider device binaries; conformance failures across all functions can point to this shared indexing path.

## Source notes
This report covers only `sources/llvm-project/offload/unittests/Conformance/device_code/KernelRunner.hpp` (35 source lines) from work item `group_006395`.

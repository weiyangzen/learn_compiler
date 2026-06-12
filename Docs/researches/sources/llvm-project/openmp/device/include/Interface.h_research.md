# Research: sources/llvm-project/openmp/device/include/Interface.h

## Purpose
This header declares the external C ABI implemented by the OpenMP device runtime: OpenMP query functions, synchronization, tasking, kernel lifecycle, reductions, parallelism, shared-memory helpers, and compiler-facing `__kmpc_*` entry points.

## Important APIs/Data Structures
It declares standard OpenMP-style functions such as `omp_get_thread_num`, `omp_get_num_threads`, `omp_get_wtime`, locks, tasking queries, and device queries. It also declares `__kmpc_target_init/deinit`, `__kmpc_parallel_*`, barrier/master/single/critical calls, task allocation/execution calls, reductions, sharing-variable helpers, and shuffle helpers.

## Control Flow
The header groups declarations by ICV, synchronization, tasking, kernel, reduction, parallelism, and misc categories. Implementations are distributed across the device `src/*.cpp` files.

## Dependencies
It includes `Shared/Environment.h` and `DeviceTypes.h`, so declarations use shared kernel environment structures and runtime ABI types.

## Integration Points
Compiler-emitted GPU OpenMP code calls these functions directly. The header is the central contract between Clang/OpenMP lowering and the device runtime bitcode.

## Risks
Duplicate declarations for some APIs, such as max-active-level functions, require consistency. Any signature mismatch with compiler-generated calls would fail linking or produce ABI bugs.

## Test/Build Signals
Device runtime link success indicates declarations match implementations. OpenMP offload execution tests validate behavioral compatibility.

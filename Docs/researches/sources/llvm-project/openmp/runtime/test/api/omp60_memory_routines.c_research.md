# Research: sources/llvm-project/openmp/runtime/test/api/omp60_memory_routines.c

## Purpose
This OpenMP runtime API test exercises OpenMP 6.0 memory-space, subspace, and allocator query routines. The source comments also state: Test OpenMP 6.0 memory management routines. Test host runtime's basic support with an emulated offload runtime. Required offload runtime interfaces We expect valid inputs within this test.

## Important APIs/Data Structures
- Includes/declarations: `stdlib.h`, `omp.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_memspace_handle_t`, `omp_allocator_handle_t`, `omp_null_allocator`, `omp_init_allocator`, `omp_alloc`, `omp_free`, `omp_destroy_allocator`, `omp_get_num_devices`, `omp_default_mem_space`, `omp_null_mem_space`, `omp_get_device_memspace`, `omp_get_device_and_host_memspace`, `omp_get_devices_memspace`, `omp_get_devices_and_host_memspace`, `omp_get_devices_all_memspace`, `omp_get_device_allocator`, `omp_get_device_and_host_allocator`, `omp_get_devices_allocator`, `omp_get_devices_and_host_allocator`, `omp_get_devices_all_allocator`, `omp_get_memspace_num_resources`, `omp_get_submemspace`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `test_user_allocator`, `test_allocator`, `test_mem_space`, `test_mem_allocator`, `test_sub_mem_space`, `main`, `NUM_DEVICES`, `CHECK_OR_RET_FAIL`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_user_allocator`, `test_allocator`, `test_mem_space`, `test_mem_allocator`, `test_sub_mem_space`, `main`.

## Dependencies
Header dependencies visible from the source are `stdlib.h`, `omp.h`. Lit feature requirements: // REQUIRES: linux. Important environment/configuration symbols referenced include `RUN`, `REQUIRES`, `NUM_DEVICES`, `CHECK_OR_RET_FAIL`, `EXIT_FAILURE`, `NULL`, `EXIT_SUCCESS`, `API`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- Timing and spin-wait loops can be sensitive to scheduler latency or oversubscription.

## Test/Build Signals
- RUN: // RUN: %libomp-compile -Wl,--export-dynamic && %libomp-run
- REQUIRES: // REQUIRES: linux

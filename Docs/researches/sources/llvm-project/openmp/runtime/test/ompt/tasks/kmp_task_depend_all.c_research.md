# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/kmp_task_depend_all.c

## Purpose

Validates OpenMP 5.x all-memory task dependence behavior and OMPT dependence reporting using manual `__kmpc_omp_task_alloc` and `__kmpc_omp_task_with_deps` calls to emulate compiler codegen for all-memory dependencies. It builds a nine-task dependency graph involving `in`, `inoutset`/`mutexinoutset`, and all-memory dependencies.

## Important APIs/Data Structures

- Local `dep`, `task_t`, and `id` structs mirror libomp compiler-runtime ABI data used for low-level task creation.
- `__kmpc_global_thread_num()`, `__kmpc_omp_task_alloc()`, and `__kmpc_omp_task_with_deps()` are declared to create selected tasks manually.
- `thunk_m()` and `thunk_s()` are task entry functions that use atomic `checker` updates to enforce all-memory and inoutset serialization.
- OpenMP `#pragma omp task depend(...)` creates the rest of the dependency graph.

## Control Flow

`main` fixes the runtime to eight non-dynamic threads and enters a `single nowait` region. It creates two independent input tasks, a mutex/inoutset-like task, all-memory tasks, two more input tasks, and a final input task on `i3`. The `checker` counter validates allowed concurrency: normal input tasks may overlap in pairs, while all-memory and mutex-style tasks must run alone. FileCheck separately verifies the emitted dependence type arrays.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, standard I/O, platform sleep support, and libomp's `__kmpc_*` task ABI. GCC is unsupported because the runtime does not receive the needed dependency information from GCC in this path.

## Integration Points

These files connect frontend/codegen-level task dependence encoding with libomp scheduling and OMPT `ompt_event_dependences` output. They are regression tests for all-memory dependence normalization, including flag-based and address-sentinel encodings.

## Risks

The tests rely on internal ABI struct layouts and flag values, so runtime ABI changes can break them. Concurrency checks depend on sleep timing but use atomic counters to make violations visible. All-memory dependence handling must ignore irrelevant addresses or additional dependencies correctly.

## Test/Build Signals

Passing output includes the expected sequence of OMPT dependence records, no concurrency errors, `checker` returning to zero, and a final `passed` line with exit status 0.

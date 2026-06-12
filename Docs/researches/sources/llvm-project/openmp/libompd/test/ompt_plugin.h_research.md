# Research: sources/llvm-project/openmp/libompd/test/ompt_plugin.h

## Purpose
This header implements an OMPT tool/helper embedded in libompd tests. It registers OMPT callbacks, collects thread/parallel/task state into thread-local storage, and exposes `ompd_tool_test`/breakpoint helpers so GDB can inspect live runtime data through OMPD.

## Important APIs/Data Structures
- `omp_t_data_t` stores OMPT state, wait id, OpenMP thread number, parallel/task data pointers, ICV snapshots, schedule kind/modifier, proc bind, frame list, and task data.
- Thread-local `thread_data` holds the current thread's captured state.
- OMPT lookup variables cache callbacks such as `ompt_get_state`, `ompt_get_task_info`, `ompt_get_parallel_info`, and `ompt_get_unique_id`.
- Callback handlers set unique ids for implicit tasks, threads, and parallel regions.
- `ompt_start_tool` returns the `ompt_initialize`/`ompt_finalize` table required by the OMPT tool interface.
- `collectThreadData`, `collectParallelData`, and `collectTaskData` gather the runtime state used by tests.
- `breakToolTest`, `ompd_tool_break`, and `ompd_tool_test` create stable debugger stop points and increment the `checks` counter.

## Control Flow
When the OpenMP runtime starts, it calls `ompt_start_tool`, which activates `ompt_initialize`. Initialization looks up required OMPT inquiry functions and registers callbacks. Test code calls `ompd_tool_test`, which snapshots thread, parallel, and task state, calls a noinline breakpoint helper, increments the test count, and invokes an extra breakpoint shim. The destructor prints the number of completed test suites.

## Dependencies
The header depends on `omp-tools.h`, `omp.h`, dynamic-loading/system headers, compiler support for `__thread`, constructor/destructor attributes, and inline assembly for the breakpoint shim.

## Integration Points
Most libompd example tests include this header to populate OMPT data that OMPD APIs later retrieve. It bridges OpenMP runtime callbacks, the C test program, and the GDB OMPD plugin.

## Risks
The file assumes the runtime provides all looked-up OMPT functions; missing callbacks could leave function pointers null. It has a local shadow declaration of `ompt_set_callback` inside `ompt_initialize`, so future edits must avoid confusing the static global. The breakpoint helpers and attributes are compiler/platform sensitive.

## Test/Build Signals
When tests run successfully, the destructor prints `Finished N testsuites.` and FileCheck patterns see debugger output after `ompd_tool_test` stops. Compile signals include successful inclusion with `-fopenmp` and generated `omp-tools.h`.

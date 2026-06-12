# Research: sources/llvm-project/openmp/libompd/src/omp-debug.cpp

## Purpose

`omp-debug.cpp` implements the main OMPD debugging library for the LLVM OpenMP runtime. It exposes OMPD initialization, version, thread, parallel, task, state, task-frame, task-function, and display-control-variable APIs by reading LLVM OpenMP runtime internals through `TargetValue` and debugger callbacks.

## Important APIs/Data Structures

- Global state: `type_sizes`, `ompd_state`, and callback pointers from `omp-debug.h`/`TargetValue`.
- Initialization/version APIs: `ompd_initialize()`, `ompd_finalize()`, `ompd_process_initialize()`, `ompd_get_omp_version()`, `ompd_get_omp_version_string()`, `ompd_get_api_version()`, and `ompd_get_version_string()`.
- Address-space and device APIs: `ompd_rel_address_space_handle()` and `ompd_device_initialize()`.
- Thread APIs: `ompd_get_thread_handle()`, `ompd_get_thread_in_parallel()`, `ompd_rel_thread_handle()`, `ompd_thread_handle_compare()`, `ompd_get_thread_id()`, and `ompd_get_state()`.
- Parallel APIs: `ompd_get_curr_parallel_handle()`, `ompd_get_enclosing_parallel_handle()`, `ompd_get_task_parallel_handle()`, `ompd_rel_parallel_handle()`, and `ompd_parallel_handle_compare()`.
- Task APIs: `ompd_get_curr_task_handle()`, `ompd_get_generating_task_handle()`, `ompd_get_scheduling_task_handle()`, `ompd_get_task_in_parallel()`, `ompd_rel_task_handle()`, `ompd_task_handle_compare()`, `ompd_get_task_frame()`, and `ompd_get_task_function()`.
- Display helpers: `ompd_get_display_control_vars()`, `ompd_rel_display_control_vars()`, and `initTypeSizes()`.

## Control Flow

`ompd_initialize()` validates the callback table and API version, stores callbacks globally, initializes `TValue::callbacks`, and initializes ICV and state tables. `ompd_process_initialize()` initializes type sizes, reads target `ompd_state`, allocates an address-space handle, and records the debugger context plus host-device kind.

Handle creation APIs validate input handles and callbacks, then use `TValue` chains to locate runtime structures. For example, current parallel lookup walks from a thread's `kmp_base_info_t` to `th_team->t` and serialized-team info; current task lookup reads `th_current_task`; thread lookup maps a native id to a thread context, reads `__kmp_gtid`, then indexes `__kmp_threads`. Parent/enclosing APIs handle both regular task/team structures and lightweight task-team (`lwt`) paths.

State and frame APIs read OMPT state fields from runtime structures. `ompd_get_task_function()` distinguishes explicit tasks via `td_flags.tasktype`; explicit tasks read the `kmp_task_t.routine` after `kmp_taskdata_t`, while implicit tasks read the team's `t_pkfn`. Display-control variables read the runtime environment block, split it on newline, and return a null-terminated vector of string pointers allocated through callbacks.

## Dependencies

The file depends on `omp-debug.h`, `TargetValue.h`, `omp.h`, `ompd-private.h`, pthread types, callback allocation/free/read/conversion functions, generated layout symbols, runtime globals such as `__kmp_openmp_version`, `__kmp_gtid`, `__kmp_threads`, `ompd_state`, `ompd_env_block`, and `ompd_env_block_size`, plus ICV/state initialization functions from sibling sources.

## Integration Points

This shared library is loaded by `ompdModule.c` through `dlopen()`. The GDB plugin passes callback functions that let this file read target memory and symbols. `TargetValue` isolates runtime layout access, while `omp-state.cpp` and `omp-icv.cpp` provide state and ICV enumeration used by GDB commands.

## Risks

The implementation is tightly coupled to LLVM OpenMP internal structs and generated OMPD metadata. Missing or stale metadata symbols break field navigation. Many compare functions subtract addresses into an `int`, which can truncate on wide address spaces. Several APIs return `ompd_rc_stale_handle` for null handles where tests sometimes also accept generic errors, so exact status semantics may be loose. Lightweight task-team handling is incomplete for `ompd_get_task_function()`, which returns `ompd_rc_bad_input` for nonzero `lwt`. Display-control parsing assumes a newline-separated environment block and must free both the raw block and pointer vector.

## Test/Build Signals

Build signals include successful compilation into the `ompd` shared library with `TargetValue.cpp`, `omp-state.cpp`, and `omp-icv.cpp`. Runtime signals include successful `ompd_initialize()`/`ompd_process_initialize()`, valid OpenMP version queries, correct thread/parallel/task traversal in the GDB plugin, successful state and task-frame reads when `ompd_state` indicates state tracking, and correct display-control-variable allocation/release. The `ompdtestapi` command set exercises many success and negative return-code paths.

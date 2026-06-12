# Research: sources/llvm-project/openmp/runtime/test/ompt/callback.h

## Purpose
Provides the shared OMPT test tool implementation, callback registration logic, and event-printing callbacks used by many OMPT lit tests.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `inttypes.h`, `omp.h`, `omp-tools.h`, `ompt-signal.h`, `stdlib.h`, `assert.h`, `../../src/kmp_platform.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `kmp_platform`, `ompt_thread_t_values`, `ompt_thread_UNDEFINED`, `ompt_thread_initial`, `ompt_thread_worker`, `ompt_thread_other`, `ompt_task_status_t_values`, `ompt_task_UNDEFINED`, `ompt_task_complete`, `ompt_task_yield`, `ompt_task_cancel`, `ompt_task_detach`, `ompt_task_early_fulfill`, `ompt_task_late_fulfill`, `ompt_task_switch`, `ompt_taskwait_complete`, `ompt_cancel_flag_t_values`, `ompt_cancel_parallel`, `ompt_cancel_sections`, `ompt_cancel_loop`, `ompt_cancel_taskgroup`, `ompt_cancel_activated`, `ompt_cancel_detected`, `ompt_cancel_discarded_task`, `ompt_work_t_values`, `ompt_work_loop`, `ompt_work_sections`, `ompt_work_single_executor`, `ompt_work_single_other`, `ompt_work_workshare`, `ompt_work_distribute`, `ompt_work_taskloop`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `format_task_type`, `assert_frame_flags`, `print_ids`, `on_ompt_callback_mutex_acquire`, `on_ompt_callback_mutex_acquired`, `on_ompt_callback_mutex_released`, `on_ompt_callback_nest_lock`, `on_ompt_callback_sync_region`, `on_ompt_callback_sync_region_wait`, `on_ompt_callback_reduction`, `on_ompt_callback_flush`, `on_ompt_callback_cancel`, `on_ompt_callback_implicit_task`, `on_ompt_callback_lock_init`, `on_ompt_callback_lock_destroy`, `on_ompt_callback_work`, `on_ompt_callback_dispatch`, `on_ompt_callback_masked`, `on_ompt_callback_parallel_begin`, `on_ompt_callback_parallel_end`, `on_ompt_callback_task_create`, `on_ompt_callback_task_schedule`, `on_ompt_callback_dependences`, `on_ompt_callback_task_dependence`, `_BSD_SOURCE`, `_DEFAULT_SOURCE`, `__STDC_FORMAT_MACROS`, `_TOOL_PREFIX`, `_OMPT_TESTS`, `get_frame_address`, `print_frame`, `print_frame_from_outlined_fn`, `define_ompt_label`, `get_ompt_label_address`, `print_current_address`, `print_possible_return_addresses`.
- Callback coverage includes `ompt_callback_t`, `ompt_callback_mutex_acquire`, `ompt_callback_mutex_acquired`, `ompt_callback_mutex_released`, `ompt_callback_nest_lock`, `ompt_callback_sync_region`, `ompt_callback_sync_region_wait`, `ompt_callback_reduction`, `ompt_callback_flush`, `ompt_callback_cancel`, `ompt_callback_implicit_task`, `ompt_callback_lock_init`, `ompt_callback_lock_destroy`, `ompt_callback_work`, `ompt_callback_dispatch`, `ompt_callback_masked`, `ompt_callback_parallel_begin`, `ompt_callback_parallel_end`, `ompt_callback_task_create`, `ompt_callback_task_schedule`, `ompt_callback_dependences`, `ompt_callback_task_dependence`, `ompt_callback_thread_begin`, `ompt_callback_thread_end`, `ompt_callback_control_tool`, `ompt_callback_error`, `ompt_callback_mutex_t`, `ompt_callback_sync_region_t`, `ompt_callback_mutex_acquire_t` with formatted event output helpers.

## Control Flow
This file is included or loaded by other tests; its control flow is exposed through helper functions, declarations, or configuration callbacks rather than a standalone `main`. The visible local call graph is centered on `format_task_type`, `assert_frame_flags`, `print_ids`, `on_ompt_callback_mutex_acquire`, `on_ompt_callback_mutex_acquired`, `on_ompt_callback_mutex_released`, `on_ompt_callback_nest_lock`, `on_ompt_callback_sync_region`, `on_ompt_callback_sync_region_wait`, `on_ompt_callback_reduction`, `on_ompt_callback_flush`, `on_ompt_callback_cancel`, `on_ompt_callback_implicit_task`, `on_ompt_callback_lock_init`, `on_ompt_callback_lock_destroy`, `on_ompt_callback_work`, `on_ompt_callback_dispatch`, `on_ompt_callback_masked`, `on_ompt_callback_parallel_begin`, `on_ompt_callback_parallel_end`, `on_ompt_callback_task_create`, `on_ompt_callback_task_schedule`, `on_ompt_callback_dependences`, `on_ompt_callback_task_dependence`, `on_ompt_callback_thread_begin`, `on_ompt_callback_thread_end`, `on_ompt_callback_control_tool`, `on_ompt_callback_error`, `ompt_initialize`, `ompt_finalize`. For OMPT cases, runtime startup calls `ompt_start_tool`/`ompt_initialize`, registers callbacks, then the OpenMP workload causes callback output before finalization.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `inttypes.h`, `omp.h`, `omp-tools.h`, `ompt-signal.h`, `stdlib.h`, `assert.h`, `../../src/kmp_platform.h`. Important environment/configuration symbols referenced include `OMPT`, `NULL`, `TEST_NEED_PRINT_FRAME_FROM_OUTLINED_FN`, `DEBUG`, `DDEBUG`, `NOP`, `GNU`, `KMP_ARCH_X86`, `KMP_ARCH_X86_64`, `X86`, `MOV`, `KMP_ARCH_PPC64`, `STW`, `PIC`, `KMP_ARCH_AARCH64`, `KMP_ARCH_AARCH64_32`, `FIXME`, `KMP_ARCH_RISCV64`, `RV64GC`, `RV64G`, `KMP_ARCH_LOONGARCH64`, `KMP_ARCH_VE`, `KMP_ARCH_S390X`, `STY`.

## Integration Points
The file has no direct `RUN:` line and is integrated by inclusion or import from other tests.

## Risks
- Timing and spin-wait loops can be sensitive to scheduler latency or oversubscription.
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- No standalone lit build/run signal is present; validation occurs through files that include or import this helper.

# Research: sources/llvm-project/openmp/runtime/src/ompt-specific.h

## Purpose
This header declares OMPT-specific internal helper APIs and defines inline utilities/macros used throughout libomp instrumentation. It is included by runtime code that needs to maintain OMPT state without depending on public tool lookup code.

## Important APIs/data structures
It declares initialization and query helpers such as `__ompt_force_initialization`, `__ompt_team_assign_id`, `__ompt_thread_assign_wait_id`, lightweight task team routines, `__ompt_get_teaminfo`, `__ompt_get_task_data`, `__ompt_get_target_task_data`, `__ompt_get_task_info_internal`, and `__ompt_get_thread_data_internal`. It defines `__ompt_task_init`, current task/team macros, return-address capture macros, `OMPT_GET_DISPATCH_CHUNK`, `ompt_get_thread`, `ompt_set_thread_state`, `ompt_get_runtime_version`, `ompt_get_work_schedule`, `OmptReturnAddressGuard`, and reduction callback macros.

## Control flow
Most logic is inline. `__ompt_task_init` clears task data, frames, and dispatch chunk data. `ompt_get_work_schedule` maps runtime schedule kinds to OMPT work schedule enums. `OmptReturnAddressGuard` stores a return address on construction only when OMPT is enabled and no address is already stored, then clears it on destruction. Reduction macros conditionally fire begin/end callbacks when optional OMPT reduction support is enabled.

## Dependencies
The header includes `kmp.h` and is active mostly under `OMPT_SUPPORT`. It depends on `__kmp_threads`, `__kmp_get_gtid`, `__kmp_thread_from_gtid`, version strings, schedule macros, OMPT structures from `ompt-internal.h`, and callback globals. Optional reduction support depends on `OMPT_OPTIONAL`.

## Integration points
Runtime entry points use `OMPT_STORE_RETURN_ADDRESS` and related macros to connect user code locations to callback events. Task creation and team management code use `__ompt_task_init`, current task/team macros, and helper declarations. Reduction, dispatch, and scheduling instrumentation use the inline macros here.

## Risks
Return-address capture relies on compiler builtins and RAII object lifetime; misuse in unusual scopes can lose or overwrite code pointers. Current task/team macros assume non-null thread, team, and task pointers. Schedule mapping must remain aligned with runtime schedule enum changes.

## Test/build signals
OMPT-enabled builds validate all inline references and declarations. Tests should verify return addresses in callbacks, reduction callbacks with `OMPT_OPTIONAL`, schedule-to-work mapping, dispatch chunk calculation for positive and negative increments, and correct behavior when OMPT is disabled.

# Research: sources/llvm-project/openmp/runtime/src/kmp_stub.h

## Purpose

`kmp_stub.h` declares the internal stub helpers implemented by `kmp_stub.cpp`. These helpers back the sequential versions of selected OpenMP/KMP control and timing APIs, storing simple process-local settings without starting the full OpenMP runtime.

## Important APIs and Data Structures

- `__kmps_set_blocktime` and `__kmps_get_blocktime` manage stub blocktime.
- `__kmps_set_dynamic` and `__kmps_get_dynamic` manage dynamic mode.
- `__kmps_set_library` and `__kmps_get_library` manage library mode.
- `__kmps_set_nested` and `__kmps_get_nested` manage nested mode.
- `__kmps_set_stacksize` and `__kmps_get_stacksize` manage stack size.
- `kmp_sched_t` is defined if `KMP_SCHED_TYPE_DEFINED` is not already set, with static, dynamic, guided, auto, and default schedule values.
- `__kmps_set_schedule` and `__kmps_get_schedule` manage schedule kind and modifier.
- `__kmps_get_proc_bind`, `__kmps_get_wtime`, and `__kmps_get_wtick` expose proc-bind and timing defaults.

## Control Flow

The header only declares functions and the schedule enum. `kmp_stub.cpp` maps public OpenMP/KMP APIs to these helpers: public setters call the corresponding `__kmps_set_*`, public getters call `__kmps_get_*`, and timing APIs are served through `__kmps_get_wtime` and `__kmps_get_wtick`. C++ consumers receive C linkage through the `extern "C"` block.

## Dependencies

The header relies on `size_t`, `kmp_proc_bind_t`, and the schedule typedef guard being available from include context, typically through `omp.h` and `kmp.h` before this header is used. It has no direct includes, so it is sensitive to include order.

## Integration Points

This header is private to the stub runtime implementation and any code that needs direct access to stub state helpers. It mirrors a subset of the runtime's ICV-related controls without exposing the full runtime data structures. The local `kmp_sched_t` definition must remain compatible with the public schedule values used by the stub's `omp_set_schedule` bridge.

## Risks

- Missing direct includes mean standalone inclusion can fail if `size_t` or `kmp_proc_bind_t` are not already declared.
- The fallback `kmp_sched_t` values must stay aligned with public/runtime schedule expectations.
- These APIs are stateful but do not imply real OpenMP runtime behavior; using them outside the stub context can produce misleading results.

## Test and Build Signals

Build signals should verify this header compiles in the intended include order with `omp.h`, `kmp.h`, and `kmp_stub.cpp`. Tests should check that public stub APIs round-trip through these declarations and that schedule values match public OpenMP values expected by callers. This research pass inspected the listed source file only; no build or test command was run.

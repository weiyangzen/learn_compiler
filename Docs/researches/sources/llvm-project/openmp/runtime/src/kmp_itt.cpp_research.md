# Research: sources/llvm-project/openmp/runtime/src/kmp_itt.cpp

## Purpose
Implements non-inline ITT Notify runtime lifecycle and error handling. It initializes ITT state, reports the OpenMP runtime version to tools, tears down the ITT library, resets global ITT dispatch state, and translates ITT loader/configuration errors into runtime warnings.

## Important APIs/Data Structures
- `__kmp_itt_initialize`, `__kmp_itt_destroy`, and `__kmp_itt_reset` are the lifecycle entry points.
- `__itt_error_handler` maps `__itt_error_code` cases to `KMP_WARNING` or structured `__kmp_msg` warnings.
- `__kmp_ittapi_clean_global` stores a clean snapshot of ITT global function-pointer state; `__kmp_itt__ittapi_global` is the active ITT global.
- Under `USE_ITT_NOTIFY`, global frame-domain hash tables and metadata handles are defined: `__kmp_itt_barrier_domains`, `__kmp_itt_region_domains`, `metadata_domain`, `string_handle_imbl`, `string_handle_loop`, and `string_handle_sngl`.
- `__kmp_itt_prepare_delay` controls delayed prepare events for spin waits.

## Control Flow
If `USE_ITT_BUILD` is disabled, the file contributes no runtime body. With ITT build support, debug builds include `kmp_itt.inl` here to emit non-inlined definitions. With notify support, initialization snapshots clean ITT global state, builds a version string from runtime version globals and optional ITT API version, creates an ITT mark, and emits it. Destroy calls `__kmp_itt_fini_ittlib`. Reset restores the global function pointer table from the clean snapshot.

The error handler receives an ITT error code and a `va_list` whose payload depends on the code. It formats missing library, missing symbol, bad environment, unknown group, unreadable environment, and system errors through the runtime i18n warning system.

## Dependencies
- Includes `kmp_config.h` and `kmp_itt.h`; notify builds also include `ittnotify_config.h`, `kmp_i18n.h`, `kmp_str.h`, and `kmp_version.h`.
- Relies on ITT Notify headers and globals, runtime version globals, and i18n message IDs.
- Platform-specific error payloads differ between Windows and non-Windows missing-module cases.

## Integration Points
- Called from runtime startup/shutdown to make OpenMP events visible to profiling and correctness tools.
- Defines storage consumed by inline instrumentation in `kmp_itt.inl`.
- ITT loader problems are surfaced through the same diagnostic path as other runtime warnings.

## Risks
- Most behavior is compile-time gated; configurations can silently become no-ops if `USE_ITT_BUILD` or `USE_ITT_NOTIFY` is off.
- `__itt_error_handler` must consume the exact varargs shape for each `__itt_error_code`; mismatches corrupt subsequent reads.
- Resetting the global ITT API state is broad and must remain synchronized with ITT Notify's global layout.

## Test/Build Signals
- Build signals include configurations with ITT disabled, ITT build enabled without notify, notify enabled, and debug inlining disabled.
- Runtime signals include version mark creation, clean shutdown through `__kmp_itt_fini_ittlib`, reset restoring ITT dispatch pointers, and warnings for simulated ITT loader/config errors.

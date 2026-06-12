# Research: sources/llvm-project/openmp/runtime/src/kmp_settings.h

## Purpose

`kmp_settings.h` is the public-internal declaration surface for the OpenMP runtime settings subsystem implemented primarily by `kmp_settings.cpp`. It declares the environment initialization, environment printing, OMPD dumping, thread-capacity, and default-team-size entry points used by other runtime translation units. It also defines the formatting macros used by settings print callbacks when emitting OpenMP-style display-environment output.

The header contains no parser table or implementation logic. Its role is to expose the settings lifecycle APIs and to keep host/device print prefixes consistent across all setting-specific print helpers.

## Important APIs and Data Structures

- `void __kmp_reset_global_vars(void);` declares a runtime reset hook for global settings state. This listed `.cpp` file does not define it, so the implementation is external to the two-file subset.
- `void __kmp_env_initialize(char const *);` initializes settings from the process environment or a supplied settings string.
- `void __kmp_env_print();` prints user-provided and effective environment settings in the legacy runtime format.
- `void __kmp_env_print_2();` delegates to display-environment printing using the current display flags.
- `void __kmp_display_env_impl(int display_env, int display_env_verbose);` emits OpenMP display-environment output, optionally verbose.
- `void __kmp_env_dump();` is declared only under `OMPD_SUPPORT` and provides debugger-facing environment export.
- `int __kmp_initial_threads_capacity(int req_nproc);` computes the initial thread array capacity from requested threads, processor count, hidden-helper threads, and max-thread limits.
- `void __kmp_init_dflt_team_nth();` declares default team-thread initialization. This listed `.cpp` file does not define it.
- `int __kmp_default_tp_capacity(int, int, int);` computes default threadprivate capacity, with a fast path when all threads were explicitly specified.
- `KMP_STR_BUF_PRINT_*` macros are the main data-shaping surface in this header. They format names, booleans, integers, unsigned 64-bit values, and strings into a `kmp_str_buf_t *buffer` using `__kmp_str_buf_print`.

## Control Flow

Other runtime code includes this header, calls `__kmp_env_initialize()` during startup or default-setting updates, and later calls one of the print/display functions when `KMP_SETTINGS` or `OMP_DISPLAY_ENV` behavior is requested. `__kmp_env_print_2()` and `__kmp_display_env_impl()` are split so callers can either use current global display flags or pass explicit display/verbose flags.

The print macros are selected at preprocessing time. When `KMP_MIC` is true, they prefix formatted settings with the localized `Device` label; otherwise they prefix with the localized `Host` label. The implementation print helpers in `kmp_settings.cpp` switch between legacy output and these macros through the global `__kmp_env_format`.

## Dependencies

The header assumes that includers have definitions for `OMPD_SUPPORT`, `KMP_MIC`, `KMP_UINT64_SPEC`, `KMP_I18N_STR`, `Host`, `Device`, `__kmp_str_buf_print`, and the `buffer`, `name`, and `value` identifiers expected by the macros. It deliberately does not include those headers itself; `kmp_settings.cpp` includes `kmp.h`, `kmp_i18n.h`, `kmp_str.h`, and related runtime headers before using the macros.

Because the macros expand directly into calls on a variable named `buffer`, they are tightly coupled to the local shape of print callbacks such as `__kmp_stg_print_bool`, `__kmp_stg_print_int`, and setting-specific print functions in `kmp_settings.cpp`.

## Integration Points

- Runtime initialization code depends on `__kmp_env_initialize()` to populate global internal-control variables from environment state.
- Runtime diagnostics and display paths depend on `__kmp_env_print()`, `__kmp_env_print_2()`, and `__kmp_display_env_impl()`.
- Debugger tooling depends on `__kmp_env_dump()` when `OMPD_SUPPORT` is enabled.
- Thread/team allocation code can call `__kmp_initial_threads_capacity()` and `__kmp_default_tp_capacity()` to size runtime arrays consistently with parsed limits.
- Settings print callbacks in `kmp_settings.cpp` depend on the `KMP_STR_BUF_PRINT_*` macros for OpenMP display formatting and host/device labeling.

## Risks

- The print macros depend on implicit local names (`buffer`, `name`, `value`). Moving them into a different callback shape or calling them with different local identifiers will fail at compile time or format the wrong object.
- Host/device labeling is controlled solely by `KMP_MIC`; incorrect feature configuration changes every display-environment line using these macros.
- `KMP_STR_BUF_PRINT_UINT64` includes a trailing semicolon in the macro body while most sibling macros do not. Existing call sites tolerate it, but it is a style inconsistency to preserve carefully when editing.
- The header declares APIs not defined in `kmp_settings.cpp` within this subset (`__kmp_reset_global_vars`, `__kmp_init_dflt_team_nth`). Refactors need to preserve external definitions and linkage.
- The header does not include the dependencies needed by its macros, so include order matters. This matches local runtime style but can surprise isolated or test-only builds.

## Test and Build Signals

- Build checks should compile both host and `KMP_MIC` configurations to verify the display macros select `Host` and `Device` prefixes correctly.
- OMPD-enabled builds should verify the conditional `__kmp_env_dump()` declaration matches its implementation.
- Settings-display tests should exercise boolean, integer, unsigned 64-bit, string, and name-only output in the new display format because each path uses a different macro.
- Link tests should ensure all declared functions resolve across the runtime, especially the two declarations whose definitions are outside this listed `.cpp` subset.

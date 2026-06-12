# Research: sources/llvm-project/openmp/runtime/src/kmp_settings.cpp

## Purpose

`kmp_settings.cpp` is the OpenMP runtime's environment-settings implementation. It maps OpenMP, LLVM `libomp`, Intel `KMP_*`, GNU compatibility `GOMP_*`, tool, allocator, affinity, scheduling, debug, and platform-specific environment variables onto runtime global state. The file centralizes parsing, validation, precedence handling, warning emission, effective-setting printing, and post-parse normalization for settings that affect team sizing, tasking, thread limits, waits, stack sizes, affinity/topology, scheduling, locks, OMPT/OMPD, and allocator behavior.

The file is intentionally table driven: each supported variable appears in `__kmp_stg_table` with a parse callback, optional print callback, per-setting data, and bookkeeping flags. Public entry points such as `__kmp_env_initialize()`, `__kmp_env_print()`, `__kmp_display_env_impl()`, and `__kmp_env_dump()` use that table to consume an environment block or report runtime-effective values.

## Important APIs and Data Structures

- `__kmp_env_initialize(char const *string)` is the main initialization API. With `string == NULL`, it parses the process environment; with a non-null string, it parses a `kmp_set_defaults()`-style settings string and then applies selected auxiliary runtime setters.
- `__kmp_env_print()`, `__kmp_env_print_2()`, and `__kmp_display_env_impl(int display_env, int display_env_verbose)` print user and effective settings. `__kmp_display_env_impl()` switches to the newer OpenMP display format by setting `__kmp_env_format = 1`.
- `__kmp_env_dump()` is compiled under `OMPD_SUPPORT` and produces a normalized settings block for OMPD consumers.
- `__kmp_initial_threads_capacity(int req_nproc)` and `__kmp_default_tp_capacity(int req_nproc, int max_nth, int all_threads_specified)` compute initial thread-vector and thread-private capacities from requested team size, detected processors, thread limits, and hidden-helper-thread state.
- `__kmp_check_stksize(size_t *val)` clamps worker stack sizes to system/runtime limits and rounds Darwin values to a 4 KiB boundary.
- `kmp_setting_t` is the core table entry: `name`, `parse`, `print`, `data`, `set`, and `defined`.
- `kmp_stg_ss_data_t`, `kmp_stg_wp_data_t`, and `kmp_stg_fr_data_t` carry extra parser context for rival stack-size variables, wait-policy/library variables, and force/deterministic reduction variables.
- `__kmp_stg_table` is the authoritative list of supported environment variables in this file. It includes entries for stack/thread limits, tasking, affinity and places, schedules, dynamic modes, locks, allocators, hidden helper tasks, display settings, and optional debug/tool/platform features.
- `__kmp_stg_init()` sorts the table, wires rivalry groups, and resets per-session `set` flags.
- Parser helpers include `__kmp_stg_parse_bool`, `__kmp_stg_parse_size`, `__kmp_stg_parse_int`, `__kmp_match_str`, `__kmp_match_with_sentinel`, and `__kmp_strcasecmp_with_sentinel`.
- Print helpers include `__kmp_stg_print_bool`, `__kmp_stg_print_int`, `__kmp_stg_print_uint64`, `__kmp_stg_print_str`, and `__kmp_stg_print_size`, with output shape controlled by `__kmp_env_format` and macros from `kmp_settings.h`.

## Control Flow

Initialization starts in `__kmp_env_initialize()`. It first calls `__kmp_stg_init()` so the settings table is sorted and rivalry metadata is installed. If parsing the real environment, it also computes `__kmp_threads_capacity` using `__kmp_initial_threads_capacity()`. It then initializes a `kmp_env_blk_t` from either the real environment or the supplied settings string.

Before parsing values, `__kmp_env_initialize()` scans the environment block and marks matching `kmp_setting_t::set` flags. This pre-pass lets later parser calls detect lower-priority variables that should be ignored when a higher-priority rival is present. It also saves the raw `KMP_BLOCKTIME` value for the `OMP_WAIT_POLICY` interaction and, when parsing the real environment, parses `KMP_WARNINGS` first so subsequent diagnostics honor the warning setting.

Affinity has extra early handling. If `KMP_AFFINITY` is present but contains only modifiers such as verbosity/warnings and no affinity type, `__kmp_affinity_notype` is set so `KMP_AFFINITY` does not suppress `OMP_PROC_BIND` or `GOMP_CPU_AFFINITY`. If a real affinity type or `OMP_PROC_BIND` is present, affinity defaults are reset so a later parse can rebuild the intended state.

The function ensures `__kmp_nested_proc_bind` exists, initializes the default affinity-format string from the message catalog, then iterates through `block.vars` and dispatches each known variable through `__kmp_stg_parse()`. That lookup calls the table parse callback and marks the setting as `defined`.

After parsing all variables, initialization finalizes lock dispatch: if user locks have not been allocated, the default lock kind becomes queuing unless overridden; dynamic or static lock vtables are then initialized. When affinity is supported and runtime initialization has not reached the middle phase, the code selects topology discovery, checks API capability, maps OpenMP proc-bind defaults, resolves hidden-helper affinity defaults, and normalizes affinity granularity/type/respect behavior. For non-null strings, `__kmp_aux_env_initialize()` applies selected settings through runtime setter APIs such as `ompc_set_num_threads`, `__kmp_aux_set_blocktime`, `ompc_set_nested`, and `ompc_set_dynamic`.

Printing flows reuse the same table. `__kmp_env_print()` gathers and sorts the real environment, prints user-visible `KMP_`, `OMP_`, and optionally `GOMP_` entries, then prints all effective settings with non-null print callbacks. `__kmp_display_env_impl()` emits an OpenMP display block, includes `_OPENMP`, and filters entries to `OMP_*` unless verbose display was requested. OMPD dumping prints every printable table entry into a normalized `name=value` block and converts "not defined" displays to `undefined`.

## Dependencies

The file depends on runtime headers for global state, platform abstractions, diagnostics, string utilities, affinity, atomics, locks, environment blocks, ITT, process IDs, and optional OMPD support: `kmp.h`, `kmp_affinity.h`, `kmp_atomic.h`, `kmp_environment.h`, `kmp_i18n.h`, `kmp_io.h`, `kmp_itt.h`, `kmp_lock.h`, `kmp_settings.h`, `kmp_str.h`, `kmp_wrapper_getpid.h`, and conditionally `kmp_dispatch_hier.h` and `ompd-specific.h`. It also uses `<ctype.h>` for character classification/conversion.

Most parse callbacks write directly to globals declared elsewhere in the runtime, including team/thread limits, blocktime, stack sizes, nested thread arrays, proc-bind arrays, affinity structures, topology methods, allocator handles, lock configuration, scheduling globals, tasking controls, tool variables, and debug controls. Diagnostics use `KMP_WARNING`, `KMP_INFORM`, `KMP_FATAL`, `KMP_MSG`, and localized strings from `KMP_I18N_STR`.

Several blocks are controlled by compile-time feature macros: `KMP_AFFINITY_SUPPORTED`, `KMP_GOMP_COMPAT`, `KMP_USE_MONITOR`, `KMP_HANDLE_SIGNALS`, `KMP_DEBUG`, `KMP_FAST_REDUCTION_BARRIER`, `KMP_USE_HIER_SCHED`, `KMP_USE_DYNAMIC_LOCK`, `KMP_USE_ADAPTIVE_LOCKS`, `USE_ITT_BUILD`, `OMPT_SUPPORT`, `OMPD_SUPPORT`, `KMP_HAVE_MWAIT`, `KMP_HAVE_UMWAIT`, and platform/architecture macros.

## Integration Points

- Runtime startup and `kmp_set_defaults()` style reconfiguration enter through `__kmp_env_initialize()`.
- Thread/team initialization consumes values parsed here, especially `OMP_NUM_THREADS`, `OMP_THREAD_LIMIT`, hidden-helper settings, and capacity calculations.
- Wait behavior integrates `KMP_BLOCKTIME`, `KMP_LIBRARY`, and `OMP_WAIT_POLICY`, including monitor wakeup recalculation when monitor support is enabled.
- Affinity and topology code consume parsed `KMP_AFFINITY`, `KMP_HIDDEN_HELPER_AFFINITY`, `GOMP_CPU_AFFINITY`, `OMP_PROC_BIND`, `OMP_PLACES`, `KMP_TOPOLOGY_METHOD`, and `KMP_HW_SUBSET`.
- Dispatch/scheduling code consumes `KMP_SCHEDULE`, `OMP_SCHEDULE`, `KMP_FORCE_MONOTONIC_DYNAMIC_SCHEDULE`, and optional hierarchical scheduling state.
- Lock code consumes `KMP_LOCK_KIND`, `KMP_NUM_LOCKS_IN_BLOCK`, adaptive-lock properties, spin-backoff settings, and consistency-check mode.
- Allocator/runtime memory code consumes `OMP_ALLOCATOR` and `KMP_MALLOC_POOL_INCR`.
- Tooling/debug integrations consume OMPT `OMP_TOOL*`, OMPD environment dumps, ITT frame settings, debug buffers, diagnostics, and parallel-range filters.

## Risks

- Precedence is order-sensitive. Rival arrays in `__kmp_stg_init()` define which variables suppress others, and `__kmp_stg_cmp()` deliberately pushes `KMP_AFFINITY` later than related variables. A new setting added without the right rival data can silently change behavior.
- Many parsers mutate global state directly and partially. A warning path often keeps earlier parsed state instead of rolling back the whole variable, so malformed compound values can leave mixed defaults and user values.
- Affinity parsing is especially fragile because `KMP_AFFINITY`, `GOMP_CPU_AFFINITY`, `OMP_PROC_BIND`, `OMP_PLACES`, topology method, hardware subset, and platform capability checks all interact after the main parse pass.
- Compile-time feature guards create many behavioral variants. A setting may exist, print, or parse differently depending on target OS, architecture, monitor support, hwloc, GOMP compatibility, debug mode, dynamic locks, OMPT, OMPD, ITT, or wait-instruction support.
- Several parsers allocate or replace strings and arrays (`proclist`, nested thread/proc-bind arrays, tool library strings, affinity format, hardware subset). Error paths and repeated `kmp_set_defaults()` calls need careful ownership handling.
- Late calls after serial, middle, parallel, or user-lock initialization are constrained. Some parsers warn and ignore late values, while others still apply safe rebindings; changing these gates can introduce hard-to-debug runtime phase bugs.
- The settings table sentinel has an empty name and null callbacks. Code that sorts or iterates must continue to exclude or tolerate that sentinel.

## Test and Build Signals

- Build coverage should compile this file under representative feature combinations: affinity on/off, GOMP compatibility on/off, debug on/off, OMPT/OMPD on/off, dynamic/adaptive locks on/off, hierarchical scheduling on/off, and platform-specific stack/affinity paths.
- Runtime tests should exercise environment precedence: `KMP_STACKSIZE` versus `GOMP_STACKSIZE` versus `OMP_STACKSIZE`, `KMP_LIBRARY` versus `OMP_WAIT_POLICY`, `KMP_DEVICE_THREAD_LIMIT` versus `KMP_ALL_THREADS`, `KMP_HW_SUBSET` versus `KMP_PLACE_THREADS`, and affinity/proc-bind/place rival combinations.
- Parser tests should include valid and invalid boolean, integer, size, list, schedule, allocator, proc-bind, affinity, place-list, and hardware-subset values, checking both final state and expected warnings.
- Display tests should cover `KMP_SETTINGS`, `OMP_DISPLAY_ENV=TRUE`, `OMP_DISPLAY_ENV=VERBOSE`, old versus new print formatting, and OMPD normalization when `OMPD_SUPPORT` is enabled.
- Phase tests should verify settings that are rejected after serial, middle, parallel, or user-lock initialization, especially `KMP_CONSISTENCY_CHECK`, `KMP_DYNAMIC_MODE`, hot teams, cancellation, affinity, and lock-kind settings.

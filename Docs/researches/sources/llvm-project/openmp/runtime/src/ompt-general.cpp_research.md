# Research: sources/llvm-project/openmp/runtime/src/ompt-general.cpp

## Purpose
This file implements the public OMPT inquiry and initialization interface for libomp. It discovers tools, initializes and finalizes callbacks, exposes runtime state/task/place information, supports control-tool callbacks, and connects registered callbacks to libomptarget.

## Important APIs/data structures
Important globals include `ompt_enabled`, `ompt_callbacks`, `ompt_start_tool_result`, `ompt_tool_module`, `ompt_archer_module`, and `libomptarget_ompt_result`. Major APIs include `ompt_pre_init()`, `ompt_post_init()`, `ompt_fini()`, `ompt_set_callback()`, `ompt_get_callback()`, OMPT inquiry functions such as `ompt_get_state`, `ompt_get_task_info`, `ompt_get_parallel_info`, place/proc queries, `ompt_get_unique_id()`, `ompt_finalize_tool()`, `__kmp_control_tool()`, and `ompt_libomp_connect()`.

## Control flow
Tool discovery first checks `OMP_TOOL` and verbose logging configuration, then tries `ompt_start_tool` in the current address space, libraries listed in `OMP_TOOL_LIBRARIES`, and on Unix the non-standard Archer fallback. `ompt_post_init()` calls the tool initializer, sets initial thread/task OMPT state, and emits initial callbacks. Callback registration writes function pointers into `ompt_callbacks` and bits into `ompt_enabled`. Finalization calls tool and libomptarget finalizers, unloads dynamic modules, and clears the enabled bitmap.

## Dependencies
The file includes `kmp_utils.h`, standard C headers, `<dlfcn.h>` on Unix, and directly includes `ompt-specific.cpp`, which is unusual but makes internal OMPT helper definitions available. Platform branches use weak symbols, Darwin `dlsym`, Windows PSAPI, `dlopen`/`LoadLibrary`, and runtime helpers such as `__kmp_str_token`, `__kmp_str_format`, affinity globals, and task/thread accessors.

## Integration points
The OpenMP runtime initialization sequence calls `ompt_pre_init()` and `ompt_post_init()`, while shutdown calls `ompt_fini()`. OMPT tools interact through the lookup function returned to `ompt_start_tool`. libomptarget calls `ompt_libomp_connect()` to reuse already registered callbacks for device/target events.

## Risks
Dynamic loading and symbol search differ significantly across OSes. Verbose init file handling can fail silently if a named file cannot be opened. Including `ompt-specific.cpp` directly creates tight translation-unit coupling. Callback state depends on both global enablement and per-callback bits, so partial initialization or failed tool initialization must leave a clean disabled state.

## Test/build signals
Tests should cover `OMP_TOOL=disabled`, unset, enabled, invalid values, `OMP_TOOL_LIBRARIES`, and `OMP_TOOL_VERBOSE_INIT` destinations. OMPT tool tests should verify callback registration return statuses, initial callbacks, inquiry APIs, and finalization. Platform builds should cover Unix weak symbols, Darwin lookup, and Windows PSAPI branches where supported.

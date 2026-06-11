# Research: sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_static.c

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_static.c`
Implements the static side of Intel ITT notify: it defines the global state object, lazy-init stubs, dynamic collector loading, legacy compatibility shims, and local fallback objects for domains/strings/counters/histograms when the collector is not yet attached or absent.

- Important symbols/configuration: `ittnotify_lib_name` chooses the shared library name by OS; `LIB_VAR_NAME` selects the env var (`INTEL_LIBITTNOTIFY32/64`) used to override the collector path; `_N_(_ittapi_global)` is the central mutable state; `api_list[]` maps exported ITT entrypoints to function-pointer slots and fallback/null implementations; `__itt_init_ittlib_name` / `__itt_fini_ittlib_name` are indirection hooks for init/fini.
- Dependencies: relies heavily on `ittnotify_config.h`, `ittnotify.h`, `legacy/ittnotify.h`, and macro-expanded API inventories from `ittnotify_static.h`; also depends on platform loader/thread helpers such as `__itt_load_lib`, `__itt_get_proc`, `__itt_mutex_*`, `__itt_thread_id`, `PTHREAD_SYMBOLS`, `DL_SYMBOLS`.
- Integration role: bridges compile-time ITT API calls to an optional runtime collector. If the collector is present, `init_ittlib` loads it and patches function pointers; if not, many APIs degrade to no-ops while object-creation helpers can still cache handles locally. It also exposes resource-release hooks used by static builds and malloc-side teardown.
- Risks: extensive macro metaprogramming makes control flow hard to audit; multiple functions lock `_ittapi_global` and then call helpers that also lock, so correctness depends on exact macro/lock behavior; `__itt_get_env_var` uses one static buffer for multiple calls; Android path detection and env mutation are platform-fragile; pointer casts between data/function pointers are non-portable but intentionally suppressed on MSVC.
- Study notes: focus first on `ITT_STUB/ITT_STUBV`, `api_list[]`, `_ittapi_global`, `__itt_get_lib_name`, `__itt_get_groups`, `init_ittlib`, and `fini_ittlib`; they explain almost the entire dispatch model.

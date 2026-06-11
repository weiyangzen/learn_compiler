# Research: sources/mold/third-party/mimalloc/src/prim/prim.c

Source group: `group-007392-f8abcc114f5f`
Grouped report: `Docs/researches/groups/group-007392-f8abcc114f5f_research.md`

## `sources/mold/third-party/mimalloc/src/prim/prim.c`
Purpose: compile-time dispatcher selecting one platform primitive backend and supplying generic process-lifecycle and allocator-init fallbacks.

- OS selection is preprocessor-driven: Windows, Apple, WASI, Emscripten, else Unix.
- When a backend does not define `MI_PRIM_HAS_PROCESS_ATTACH`, this file installs generic process attach/detach hooks using constructor/destructor attributes or a C++ static object to call `_mi_process_load`/`_mi_process_done`.
- When a backend does not define `MI_PRIM_HAS_ALLOCATOR_INIT`, it provides default no-op implementations for `_mi_is_redirected`, `_mi_allocator_init`, and `_mi_allocator_done`.
- Integration role: this is the only translation-unit entry that chooses the low-level backend and normalizes missing lifecycle hooks.
- Risk: behavior depends heavily on toolchain-specific constructor ordering; comments acknowledge this is “best effort” outside explicit backend support.
- Study note: this file is small but important because it defines where process initialization originates on non-Windows/non-specialized builds.

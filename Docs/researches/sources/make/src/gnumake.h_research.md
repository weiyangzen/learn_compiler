# Research: sources/make/src/gnumake.h

## Purpose
`gnumake.h` is the public ABI header for dynamic objects loaded into GNU Make. It lets loadable modules allocate memory in Make's context, expand/evaluate Make syntax, and register new Make functions.

## Important APIs and Data Structures
`GMK_ABI_VERSION` identifies the plugin ABI version passed to setup functions. `gmk_floc` carries source filename and line number information into plugin setup or evaluation. `gmk_func_ptr` is the callback type for plugin-defined Make functions.

The exported functions are `gmk_free()`, `gmk_alloc()`, `gmk_eval()`, `gmk_expand()`, and `gmk_add_function()`. Function registration supports `GMK_FUNC_DEFAULT` and `GMK_FUNC_NOEXPAND`, where `GMK_FUNC_NOEXPAND` asks Make to pass raw arguments to the callback.

`GMK_EXPORT` maps to `__declspec(dllexport)` or `__declspec(dllimport)` on Windows and is empty elsewhere.

## Control Flow
This header describes the dynamic load lifecycle: Make calls a setup function named from the object or explicitly supplied in the makefile, passing the ABI version and a `gmk_floc`. On unload, Make can call a derived `<object>_gmk_unload()` function.

## Dependencies
The header is self-contained and uses only C types. Its implementation contract is fulfilled by `load.c` for module loading and `loadapi.c` for the exported API functions.

## Integration Points
External plugins include this header. Inside GNU Make, `loadapi.c` implements the declared functions and `load.c` invokes setup/unload symbols. `guile.c` also uses `gmk_add_function()`, `gmk_expand()`, and `gmk_eval()` as an internal consumer of the same API style.

## Risks
The ABI version is currently a single integer and modules must reject incompatible versions themselves if needed. Plugin callbacks must return memory allocated by `gmk_alloc()` or `NULL`; returning other storage risks invalid frees by Make. Function names and argument counts are limited to 255 by the documented contract.

## Test and Build Signals
Builds should verify symbol export/import behavior on Windows and normal linkage on POSIX. Runtime tests should load a small GPL-compatible plugin, call `gmk_expand()`, `gmk_eval()`, and a registered function, then confirm returned strings are freed through `gmk_free()`.

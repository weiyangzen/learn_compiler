# Research: sources/make/src/loadapi.c

## Purpose
`loadapi.c` implements the functions exported by `gnumake.h` for dynamically loaded GNU Make objects. It gives plugins controlled access to Make memory allocation, string expansion, Makefile evaluation, and custom function registration.

## Important APIs and Data Structures
The implemented API functions are `gmk_alloc()`, `gmk_free()`, `gmk_eval()`, `gmk_expand()`, and `gmk_add_function()`.

`gmk_eval()` adapts public `gmk_floc` into internal `floc`, preserves the variable expansion buffer with `install_variable_buffer()` and `restore_variable_buffer()`, duplicates the input because `eval_buffer()` currently expects mutable storage, and evaluates it.

`gmk_add_function()` registers plugin callbacks through `define_new_function()` using `reading_file` as the current source context.

## Control Flow
`gmk_alloc()` returns `xmalloc(len)`. `gmk_free()` calls `free()`. `gmk_expand()` returns `allocated_expand_string(ref)`, leaving ownership to the caller. `gmk_eval()` optionally creates an internal location object, installs a fresh variable buffer, evaluates a duplicated buffer, frees it, and restores the previous variable buffer. `gmk_add_function()` directly delegates registration.

## Dependencies
The file includes `makeint.h`, `dep.h`, `filedef.h`, and `variable.h`. It depends on Make allocation, evaluation, expansion, variable-buffer, and function-definition internals.

## Integration Points
Loaded modules call these functions after being initialized by `load.c`. `gnumake.h` is the public declaration layer. `guile.c` uses the same conceptual API internally for `gmk-expand`, `gmk-eval`, and function registration.

## Risks
Plugin memory ownership is strict: strings returned by `gmk_expand()` should be released with `gmk_free()`, and strings returned from plugin functions must be allocated with `gmk_alloc()`. `gmk_eval()` executes arbitrary Make syntax and can mutate global build state. Buffer preservation is essential because evaluation may occur while another expansion is active; changing that sequence can corrupt nested expansions.

## Test and Build Signals
Runtime plugin tests should allocate and free memory, expand variables, evaluate new makefile definitions, register functions with min/max argument counts and flags, and validate source-location reporting through `gmk_floc`. Leak tests should exercise repeated `gmk_eval()` and `gmk_expand()` calls.

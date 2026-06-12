# Research: sources/llvm-project/openmp/runtime/src/kmp_environment.h

## Purpose

`kmp_environment.h` declares the OpenMP runtime's portable environment-variable API. It provides a small C-linkage interface for process environment access and for read-only environment block snapshots.

The header separates consumers from Unix and Windows environment API differences and documents ownership rules for returned strings and block storage.

## Important APIs and Data Structures

- `char *__kmp_env_get(char const *name)` returns a copy of an environment variable value or `NULL`.
- `void __kmp_env_free(char const **value)` frees and nulls a value returned by `__kmp_env_get`.
- `int __kmp_env_exists(char const *name)` checks existence without returning the value.
- `void __kmp_env_set(char const *name, char const *value, int overwrite)` sets a variable.
- `void __kmp_env_unset(char const *name)` removes a variable.
- `struct __kmp_env_var` and `kmp_env_var_t` represent one variable as `char *name` and `char *value`.
- `struct __kmp_env_blk` and `kmp_env_blk_t` represent an environment snapshot with a bulk string buffer, an array of variable views, and a count.
- `__kmp_env_blk_init`, `__kmp_env_blk_free`, `__kmp_env_blk_sort`, and `__kmp_env_blk_var` manage and query snapshots.

## Control Flow

The header itself has no implementation flow. It describes two usage modes for `kmp_env_blk_t`: initialize from the current process environment by passing `NULL`, or initialize from a vertical-bar-separated string such as `KMP_WARNING=1|KMP_AFFINITY=none`.

Consumers can optionally sort the block, iterate through `block.vars`, query a value by name, and then free the block. The block is intended as a read-only collection after initialization.

## Dependencies

The header has no direct includes. It uses only pointer and integer types plus C linkage guards, so it can be included by C or C++ runtime code.

Implementation dependencies live in `kmp_environment.cpp`, which supplies platform-specific behavior and runtime allocation.

## Integration Points

Runtime configuration parsing uses these declarations to read `KMP_*`, `OMP_*`, and related variables without binding callers to OS APIs. Tests and synthetic configuration paths can use `__kmp_env_blk_init` with a string to parse environment-like data without modifying the process environment.

The C-linkage block allows C++ runtime files and C-style utility code to share the same symbols.

## Risks

- The ownership rule for `__kmp_env_get` is part of the API. Freeing with the wrong allocator or forgetting to call `__kmp_env_free` can leak or corrupt memory.
- `kmp_env_blk_t` exposes raw pointers, but they are owned by the block. Callers must not free individual names or values.
- The comment refers to `__kmp_env_block_free`, while the declared function is `__kmp_env_blk_free`; consumers must use the declared spelling.
- Adding includes or changing linkage can affect many low-level runtime consumers.

## Test and Build Signals

Build signals should compile consumers as both C and C++ where applicable and verify symbol names match the implementation in `kmp_environment.cpp`.

Runtime signals should cover process environment get/set/unset/existence and block initialization from both real and synthetic environments.

No build or test command was run for this report; the file was inspected directly.

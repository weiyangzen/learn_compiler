# Research: sources/llvm-project/openmp/runtime/src/kmp_environment.cpp

## Purpose

`kmp_environment.cpp` implements OS-independent helpers for reading, writing, unsetting, copying, sorting, and querying environment variables. It hides Unix versus Windows environment APIs behind the runtime's `__kmp_env_*` functions.

The file also supports immutable snapshots of environment blocks, either from the current process environment or from a runtime string format where variables are separated by vertical bars.

## Important APIs and Data Structures

- `__kmp_env_get(char const *name)` returns a heap-allocated copy of an environment variable value or `NULL` when missing.
- `__kmp_env_free(char const **value)` frees values returned by `__kmp_env_get` and nulls the caller's pointer.
- `__kmp_env_exists(char const *name)` returns whether a variable exists.
- `__kmp_env_set(char const *name, char const *value, int overwrite)` sets a process environment variable, respecting the overwrite flag.
- `__kmp_env_unset(char const *name)` removes a variable.
- `__kmp_env_blk_init(kmp_env_blk_t *block, char const *bulk)` initializes an environment block from either the current process environment or a `NAME=VALUE|...` string.
- `__kmp_env_blk_sort(kmp_env_blk_t *block)` sorts block variables by name using `qsort`.
- `__kmp_env_blk_free(kmp_env_blk_t *block)` frees snapshot memory.
- `__kmp_env_blk_var(kmp_env_blk_t *block, char const *name)` linearly searches a snapshot for a variable value.
- `kmp_env_var_t` stores `name` and `value` pointers into the snapshot bulk buffer; `kmp_env_blk_t` owns the bulk buffer, variable array, and count.

## Control Flow

Simple environment access branches by platform. On Unix, `getenv`, `setenv`, and `unsetenv` are used, with returned values copied into runtime-owned memory. On Windows, `GetEnvironmentVariable`, `SetEnvironmentVariable`, `GetEnvironmentStrings`, and `FreeEnvironmentStrings` are used because the Windows OS environment and C runtime environment can diverge when DLLs are involved.

Environment block initialization has three parse paths. If a string is supplied, `___kmp_env_blk_parse_string` copies it, counts `|` delimiters, tokenizes variables, splits each variable at `=`, and stores pointers into the copied bulk string. On Windows with `bulk == NULL`, `___kmp_env_blk_parse_windows` copies the double-null-terminated environment block and splits each string in place. On Unix with `bulk == NULL`, `___kmp_env_blk_parse_unix` counts `environ`, copies all strings into one contiguous buffer, and splits each copied entry.

Sorting uses `___kmp_env_var_cmp`, which compares variable names with `strcmp`. Lookup scans the variable array and returns the stored value pointer for the first exact name match.

## Dependencies

The file includes `kmp_environment.h`, `kmp.h`, `kmp_i18n.h`, `kmp_os.h`, and `kmp_str.h`. It depends on runtime allocation and fatal-reporting macros such as `KMP_INTERNAL_MALLOC`, `KMP_INTERNAL_FREE`, `KMP_FATAL`, `__kmp_fatal`, `KMP_MSG`, and `KMP_ERR`.

Unix builds depend on `stdlib.h`, `string.h`, and `environ`, with Darwin using `_NSGetEnviron`. Windows builds depend on `<windows.h>` and environment APIs.

String parsing depends on runtime helpers such as `__kmp_str_format`, `__kmp_str_token`, `__kmp_str_split`, and `__kmp_str_free`.

## Integration Points

Runtime settings parsing integrates through `__kmp_env_get`, `__kmp_env_exists`, and environment block snapshots. Higher-level configuration code can read real environment variables or parse synthetic blocks such as `"KMP_WARNING=1|KMP_AFFINITY=none"`.

Diagnostics integrate with `kmp_i18n.h` messages such as `CantGetEnvVar`, `CantSetEnvVar`, and `CantGetEnvironment`. Allocation integrates with the runtime's internal memory wrappers, not plain `malloc`/`free`.

Windows integration is deliberately through Win32 environment APIs rather than C `getenv`, preserving visibility of variables updated outside the C runtime copy.

## Risks

- Ownership is strict. `__kmp_env_get` returns memory that must be freed with `__kmp_env_free`; block variable names and values point into `block->bulk` and become invalid after `__kmp_env_blk_free`.
- Parser behavior mutates copied environment strings in place. Callers must not expect `block->bulk` to preserve original delimiters.
- `__kmp_env_blk_var` is linear even after sorting; sorting is for deterministic iteration, not faster lookup.
- Windows empty-variable and missing-variable behavior depends on `GetLastError`, and subtle mistakes can misclassify an empty value as missing or fatal.
- The code has platform-exclusive branches, so changes can compile on Unix while breaking Windows, or the reverse.

## Test and Build Signals

Build signals should include Unix, Darwin, and Windows runtime builds. Windows tests are especially important because that path avoids C `getenv` and parses double-null-terminated environment strings.

Runtime tests should cover existing variables, missing variables, empty values, overwrite and no-overwrite sets, unset behavior, synthetic block parsing with empty delimiters, variables without `=`, block sorting, block lookup, and cleanup.

No build or test command was run for this report; the file was inspected directly.

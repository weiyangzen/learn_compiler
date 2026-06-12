# Research: sources/newlib-cygwin/newlib/libc/posix/glob.c

## Purpose
`glob.c` implements pathname pattern expansion, including POSIX globbing plus extensions for quoting, tilde expansion, brace expansion, alternate directory functions, match limits, and magic-character reporting.

## Important APIs/data structures
Public APIs are `glob` and `globfree`. Internal helpers include `globexp1`, `globexp2`, `globtilde`, `glob0`, `glob1`, `glob2`, `glob3`, `globextend`, `match`, `g_opendir`, `g_lstat`, `g_stat`, `g_strchr`, and `g_Ctoc`. The internal `Char` type stores pattern characters plus meta/protection bits such as `M_QUOTE`, `M_PROTECT`, `M_ALL`, `M_ONE`, `M_SET`, and `M_RNG`.

## Control flow
`glob` initializes or appends to `glob_t`, copies the input pattern into a protected `Char` buffer, and dispatches to brace expansion or normal expansion. `glob0` detects magic and handles no-match policies. `glob1` and `glob2` recursively split path components, while `glob3` opens directories and matches entries. `globextend` appends results to `gl_pathv`, and `globfree` releases them. Wrapper helpers honor `GLOB_ALTDIRFUNC` when supplied.

## Dependencies
The file is excluded for Cygwin and under `_NO_GLOB`. It includes filesystem, directory, password, glob, errno, limits, and string headers plus `collate.h`. It depends on directory functions, stat/lstat, malloc/realloc/free, and optional passwd database functions for tilde expansion.

## Integration points
`glob` builds on `fnmatch`-like pattern rules and the fallback or target directory APIs. Collation support can affect range matching. Shell-like consumers use it to expand user patterns before command execution or file operations.

## Risks
Path and pattern buffers are bounded by `MAXPATHLEN`, so long inputs can fail or be truncated depending on path. Recursive brace and directory expansion can consume significant memory or time; `GLOB_LIMIT` mitigates some cases. Alternate directory callbacks must match expected semantics. Correct cleanup on partial failure is essential to avoid leaks.

## Test/build signals
Tests should cover simple literals, `*`, `?`, bracket ranges, escaped metacharacters, no-match flags, append/offets, sorting, brace expansion, tilde expansion, alternate directory functions, `GLOB_LIMIT`, and `globfree` leak checks.

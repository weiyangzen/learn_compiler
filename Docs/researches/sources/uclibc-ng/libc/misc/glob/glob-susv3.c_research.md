# Research: sources/uclibc-ng/libc/misc/glob/glob-susv3.c

## Purpose
`glob-susv3.c` is a compact SUSv3-oriented glob implementation imported from Rich Felker/musl-style code, with shared helper symbols for the 64-bit build.

## Important APIs/Data Structures
- `struct match` is a linked list node whose trailing `name` storage becomes the final `gl_pathv` entry.
- `__glob_is_literal` checks whether a pattern segment has metacharacters.
- `__glob_append` allocates a match node and optionally appends `/` for `GLOB_MARK`.
- `__glob_match_in_dir` recursively matches path components inside a directory.
- `__glob_ignore_err`, `__glob_freelist`, `and __glob_sort` provide default error handling, cleanup, and lexical sorting.
- Public APIs are `glob` and `globfree`, macro-renamed to `glob64`/`globfree64` in `glob64-susv3.c`.

## Control Flow
`glob` chooses an initial directory (`/` or empty), initializes/appends `glob_t`, invokes `__glob_match_in_dir` for the remaining pattern, converts no-match cases to `GLOB_NOCHECK` or `GLOB_NOMATCH`, allocates or grows `gl_pathv`, transfers each linked match name into the result vector, sorts unless `GLOB_NOSORT`, and returns the accumulated error code. `__glob_match_in_dir` splits one path component, opens the directory, handles inaccessible directories and empty final components, loops with `readdir_r`, filters literal or `fnmatch` matches, recurses for remaining path components, and marks directories when requested.

## Dependencies
- `fnmatch` for non-literal pattern segment matching.
- Directory APIs `opendir`, `readdir_r/readdir64_r`, `and closedir`.
- Filesystem APIs `stat`/`stat64` and dirent `d_type` hints.
- `glob.h flags such as GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_ERR`, `GLOB_MARK`, `GLOB_NOCHECK`, `GLOB_NOSORT`, `and GLOB_NOESCAPE`.
- Large-file macros when `BUILD_GLOB64` or `__GLOB64` is active.

## Integration Points
- Provides the non-GNU glob variant selected when `UCLIBC_HAS_GNU_GLOB` is not set.
- Shares helper definitions with `glob64-susv3.c` while avoiding duplicate copies under `__GLOB64`.
- Consumes the same public `glob_t` ABI expected by libc callers.

## Risks
- `globfree` depends on result names pointing inside `struct match` allocations and subtracts `offsetof(struct match, name)`; foreign strings in `gl_pathv` would be unsafe.
- `readdir_r` and stack-sized `de_buf` depend on `NAME_MAX` and dirent sizing assumptions.
- Directory marking uses `d_type` when present and stat fallback otherwise; unknown types can change behavior.
- Recursive component matching can allocate variable-length stack buffers proportional to path components.
- This variant lacks GNU extension behavior present in `glob.c`, so configuration changes are externally visible.

## Test/Build Signals
- SUSv3 glob builds should compile `glob-susv3.o` and expose `glob`/`globfree` hidden definitions.
- Tests should cover absolute and relative roots, component recursion, literal patterns, wildcard patterns, `GLOB_NOCHECK`, `GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_MARK`, `GLOB_NOSORT`, inaccessible directories, and error callbacks.
- 64-bit wrapper tests should confirm helper sharing and `globfree64` allocation ownership.

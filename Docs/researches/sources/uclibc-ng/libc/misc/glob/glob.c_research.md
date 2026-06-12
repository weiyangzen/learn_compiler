# Research: sources/uclibc-ng/libc/misc/glob/glob.c

## Purpose
`glob.c` is the GNU-style pathname expansion implementation for uClibc, with optional macro reuse for `glob64` when `COMPILE_GLOB64` is defined.

## Important APIs/Data Structures
- Public APIs are `glob`, `globfree`, `and under COMPILE_GLOB64`, `glob64 and globfree64` through macros.
- `glob_pattern_p` detects metacharacters with optional backslash quoting.
- `__collated_compare` sorts pathnames using `strcoll`.
- `__prefix_array` prepends directory names to matched basenames.
- `glob_in_dir scans one directory component using fnmatch`, `directory callbacks`, `stat`, `readdir`, `and optional d_type` filtering.
- Optional brace and tilde expansion code is present behind disabled feature macros.

## Control Flow
`glob validates arguments and flags`, `initializes or appends to glob_t`, `splits the pattern into directory and filename components`, `optionally handles special tilde and brace cases when enabled`, `recursively expands directory components containing metacharacters`, `calls glob_in_dir for final components`, `prefixes directory names`, `appends directory slashes for GLOB_MARK`, `and sorts new results unless GLOB_NOSORT is set. glob_in_dir handles literal fast paths`, `GLOB_NOCHECK/GLOB_NOMAGIC`, `directory opening errors`, `fnmatch filtering`, `symlink target checks`, `path-vector growth`, `and cleanup. globfree` releases result strings and the vector.

## Dependencies
- `fnmatch` from the listed fnmatch subsystem.
- Directory APIs `opendir`, `readdir/readdir64`, `and closedir`.
- Filesystem APIs `stat`/`stat64` and optional alternate directory functions in `glob_t`.
- `glob.h flags including GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_ERR`, `GLOB_MARK`, `GLOB_NOCHECK`, `GLOB_NOMAGIC`, `GLOB_NOSORT`, `GLOB_ONLYDIR`, `GLOB_PERIOD`, `GLOB_NOESCAPE`, `and GLOB_ALTDIRFUNC`.
- Optional dirent `d_type` support.

## Integration Points
- Provides the GNU glob semantic variant selected by the glob make rules when `UCLIBC_HAS_GNU_GLOB` is enabled.
- Feeds shell-like pathname expansion users in libc consumers.
- Shares helper symbol declarations with the 64-bit wrapper and hides public symbols with `libc_hidden_def`.

## Risks
- Recursive directory globbing must clean both intermediate `dirs` and partial `pglob` results on errors.
- The code mixes `alloca`, `malloc`, `and realloc; memory ownership differs between linked temporary matches and final gl_pathv` entries.
- Directory callback mode must use the caller-provided operations consistently or virtual filesystems break.
- Symlink and `GLOB_ONLYDIR` behavior depends on `d_type` when available and stat fallback otherwise.
- Disabled brace/tilde code can still affect maintenance because it references helpers and flags.

## Test/Build Signals
- GNU glob builds should compile `glob.o` and expose `glob`/`globfree` hidden definitions.
- Tests should cover literal patterns, wildcards, bracket syntax via fnmatch, recursive directory components, no-match behavior, `GLOB_NOCHECK`, `GLOB_NOMAGIC`, `GLOB_APPEND`, `GLOB_DOOFFS`, `GLOB_MARK`, `GLOB_NOSORT`, `GLOB_ONLYDIR`, `GLOB_PERIOD`, `GLOB_NOESCAPE`, `GLOB_ERR`, `and GLOB_ALTDIRFUNC`.
- Memory tests should verify `globfree` frees appended and offset vectors without leaks.

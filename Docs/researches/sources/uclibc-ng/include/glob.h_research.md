# Research: sources/uclibc-ng/include/glob.h

## Purpose
`glob.h` declares POSIX/GNU pathname expansion. It defines match flags, result structures, error codes, and large-file variants for collecting filesystem paths matching shell-style patterns.

## Important APIs/data structures
The main types are `glob_t and`, `under large-file support`, `glob64_t. Both store gl_pathc`, `gl_pathv`, `and gl_offs; GNU glob support adds gl_flags and alternate directory function pointers (gl_opendir`, `gl_readdir`, `gl_closedir`, `gl_lstat`, `gl_stat). APIs are glob`, `globfree`, `glob64`, `globfree64`, `and GNU glob_pattern_p. Flags include GLOB_ERR`, `GLOB_MARK`, `GLOB_NOSORT`, `GLOB_DOOFFS`, `GLOB_NOCHECK`, `GLOB_APPEND`, `GLOB_NOESCAPE`, `GLOB_PERIOD`, `and GNU extensions such as GLOB_BRACE`, `GLOB_TILDE`, `and GLOB_ALTDIRFUNC`.

## Control flow
Callers initialize or reuse a `glob_t`, call `glob(pattern, flags, errfunc, pglob)`, inspect `gl_pathv`, and then call `globfree`. With `GLOB_APPEND`, results accumulate across calls. Error callbacks can abort traversal when directory reads fail.

## Dependencies
The header includes `<sys/cdefs.h> and locally arranges size_t availability. GNU alternate stat/readdir pointer types depend on forward declarations of struct stat`, `struct stat64`, `struct dirent`, `and struct dirent64. Large-file behavior depends on __USE_FILE_OFFSET64`, `__USE_LARGEFILE64`, `__REDIRECT_NTH`, and compiler support.

## Integration points
Shells, utilities, package scripts, and filename matchers use this API. It integrates with `fnmatch`, directory scanning, stat/lstat, allocation, and feature-test policy.

## Risks
Some GNU flags are defined even though comments note uClibc GNU glob does not support all corresponding behavior. Alternate directory functions create ABI coupling through function pointer signatures. Large-file redirection differs for old compilers.

## Test/build signals
Compile tests should cover POSIX-only, GNU glob, X/Open, and large-file modes. Runtime tests should verify sorting, offsets, append, no-match behavior, error callback aborts, dotfile matching, alternate directory functions if enabled, and `glob_pattern_p`.

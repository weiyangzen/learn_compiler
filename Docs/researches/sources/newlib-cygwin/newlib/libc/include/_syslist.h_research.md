# Research: sources/newlib-cygwin/newlib/libc/include/_syslist.h

## Purpose
This internal header maps newlib's underscored syscall names to host-provided C names when the target lacks underscored syscall symbols. It also maps directory functions for systems without native opendir support.

## Important APIs/data structures
Under `MISSING_SYSCALL_NAMES`, macros map `_close`, `_execve`, `_fcntl`, `_fork`, `_fstat`, `_getpid`, `_gettimeofday`, `_isatty`, `_kill`, `_link`, `_lseek`, `_mkdir`, `_open`, `_read`, `_sbrk`, `_stat`, `_times`, `_unlink`, `_wait`, `_write`, and `_getentropy` to their non-underscored forms. Directory macros map `_opendir`, `_readdir`, and `_closedir`.

## Control flow
There is no runtime logic. The preprocessor selects mappings based on `MISSING_SYSCALL_NAMES` and `HAVE_OPENDIR`.

## Dependencies
It has no includes and depends only on build configuration macros.

## Integration points
Low-level libc syscall wrappers and POSIX directory code include this mapping to resolve target-specific symbol naming conventions.

## Risks
Incorrectly defining `MISSING_SYSCALL_NAMES` can redirect calls to unavailable or semantically different host functions. Directory fallbacks assume compatible `open`, `getdents`, and `close` behavior.

## Test/build signals
Target builds should link syscall wrappers successfully with and without underscored symbols. Directory tests should cover the fallback path when `HAVE_OPENDIR` is absent.

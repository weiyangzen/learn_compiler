# Research: sources/newlib-cygwin/newlib/libc/stdlib/system.c

## Purpose
Implements `system` and `_system_r`, dispatching to target-provided `_system`, Unix/Cygwin shell execution, or `ENOSYS` stubs depending on build macros.

## Important APIs/Data Structures
Exports `_system_r(struct _reent *, const char *)` and public `system(const char *)` unless `_REENT_ONLY`. Unix paths build `argv = {"sh", "-c", s, NULL}` and use `environ`.

## Control Flow
If `HAVE_SYSTEM`, `_system_r` delegates to `_system`. If `NO_EXEC`, command calls fail with `ENOSYS` while `system(NULL)` reports no command processor. Unix/Cygwin `system(NULL)` returns `1`, while command execution forks/vforks, execs shell, waits, and returns the shell exit status byte.

## Dependencies
Uses `<errno.h>`, `<unistd.h>`, `<_syslist.h>`, `<reent.h>`, `_fork_r`, `_execve`, `_wait_r`, `vfork`, `getenv`, and target macros.

## Integration Points
Target configuration controls whether command execution exists. Cygwin honors `SH_PATH` before falling back to `/bin/sh`.

## Risks
Signal handling and wait semantics are minimal compared with full POSIX `system`. Child exec failure exits with status 100. Non-Unix targets default to `ENOSYS`.

## Test/Build Signals
Build matrix should cover `HAVE_SYSTEM`, `NO_EXEC`, Unix, Cygwin, and bare targets. Runtime tests should check `system(NULL)`, command status, fork failure, and shell path behavior where applicable.

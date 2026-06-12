# Research: sources/uclibc-ng/libc/unistd/exec.c

## Purpose

Shared implementation body for the exec-family wrappers selected by `L_*` macros.

## Important APIs/Data Structures

Contains `execl`, `execv`, `execle`, `execlp`, `execvp`, `execvpe`, and no-MMU `__exec_alloc` behind preprocessor selectors. It defines `EXEC_ALLOC` strategy macros, default PATH `:/bin:/usr/bin`, and `/bin/sh` fallback for `ENOEXEC`.

## Control Flow

List-style wrappers count variadic arguments, allocate an argv vector, and call `execve`. PATH-search wrappers validate the file name, search each PATH element, call `execve`, and on `ENOEXEC` rebuild argv to run `_PATH_BSHELL` with the script path.

## Dependencies

Depends on stdio/stdlib/string/errno/stdarg/limits/unistd, `<paths.h>`, `<sys/mman.h>`, `__environ`, `execve`, and MMU/no-MMU allocation policy.

## Integration Points

Integrated through thin selector files (`execl.c`, `execvp.c`, etc.) and no-MMU allocation helper builds.

## Risks

The risks are PATH-search edge cases, variadic argv counting, no-MMU allocation leaks across vfork-like flows, and preserving errno after failed search attempts.

## Test/Build Signals

Signals are exec-family tests for direct paths, PATH search, empty names, overlong names, `ENOEXEC` script fallback, custom envp, and no-MMU builds.

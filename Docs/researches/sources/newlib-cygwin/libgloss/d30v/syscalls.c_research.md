# Research: sources/newlib-cygwin/libgloss/d30v/syscalls.c

## Purpose
Provides d30v libgloss runtime support for implements `__set_errno`; terminates the program through the simulator/host exit path; opens host-side files for newlib file descriptors; closes a host-side file descriptor. The file is 147 lines and belongs to the `d30v` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__set_errno`, `_exit`, `open`, `close`, `read`, `write`, `lseek`, `unlink`, `getpid`, `kill`, `fstat`, `__argvlen`, `__argv`, `chdir`, `stat`, `chmod`, `utime`, `time`.
- Assembly/linker-visible labels: `__syscall`.
- Included interfaces: `<stdlib.h>`, `<time.h>`, `"syscall.h"`.

## Control flow
- D30V syscall wrappers funnel arguments into `__syscall`, whose inline assembly executes simulator trap 31 and branches to errno handling for negative results.
- Time-related functions either delegate to host time service or synthesize `timeval` data from a seconds value; unsupported process-time accounting returns an error.

## Dependencies
- Direct includes are `<stdlib.h>`, `<time.h>`, `"syscall.h"`.
- Referenced syscall/host operation constants include `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_unlink`, `SYS_getpid`, `SYS_kill`, `SYS_fstat`, `SYS_argvlen`, `SYS_argv`, `SYS_chdir`, `SYS_stat`, `SYS_chmod`, `SYS_utime`, `SYS_time`.
- Runtime/link dependencies: global `errno` and newlib error reporting, reentrant errno accessor.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.
- `struct stat` layout conversion is target-sensitive; missing fields or mode bits can affect stdio and filesystem probing.

## Test/build signals
- Smoke tests should link a minimal newlib program that exercises stdio or direct file-descriptor I/O under the architecture simulator/hosted debugger.
- Time validation should compare `time`, `gettimeofday`, and unsupported `times` behavior under the simulator.

## File-Specific Notes
- The file mentions operation constants `SYS_exit`, `SYS_open`, `SYS_close`, `SYS_read`, `SYS_write`, `SYS_lseek`, `SYS_unlink`, `SYS_getpid`, `SYS_kill`, `SYS_fstat`, `SYS_argvlen`, `SYS_argv`.
- Notable implementation tokens are `__syscall`, `trap`, `errno`, `SYS_`.
- Source comments identify the component as: syscalls.c -- provide system call support via trap 31 Read bytes, using simulator trap 31.

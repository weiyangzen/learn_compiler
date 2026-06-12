# Research: sources/newlib-cygwin/libgloss/fr30/syscalls.c

## Purpose
Provides fr30 libgloss runtime support for reads bytes from a host-side file descriptor; moves a host-side file descriptor offset or reports non-seekability; writes bytes to a host-side file descriptor; opens host-side files for newlib file descriptors. The file is 147 lines and belongs to the `fr30` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `_read`, `_lseek`, `_write`, `_open`, `_close`, `_exit`, `_sbrk`, `_fstat`, `_unlink`, `_isatty`, `_raise`, `_times`, `_kill`, `_getpid`.
- Included interfaces: `<sys/stat.h>`, `"../syscall.h"`.

## Control flow
- FR30 wrappers load the syscall number into `r0`, issue interrupt `#10`, and return the simulator-provided result.
- Heap allocation keeps a static break pointer, initializes it from a linker symbol on first use, checks the requested increment against an upper bound when available, and returns the previous break or `(void *)-1`.

## Dependencies
- Direct includes are `<sys/stat.h>`, `"../syscall.h"`.
- Referenced syscall/host operation constants include `SYS_read`, `SYS_lseek`, `SYS_write`, `SYS_open`, `SYS_close`, `SYS_exit`.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.

## Risks
- Heap growth is not synchronized and depends on linker bounds; negative increments, stack collisions, or off-by-one heap-end checks can corrupt memory.
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.
- `struct stat` layout conversion is target-sensitive; missing fields or mode bits can affect stdio and filesystem probing.

## Test/build signals
- Smoke tests should link a minimal newlib program that exercises stdio or direct file-descriptor I/O under the architecture simulator/hosted debugger.
- Allocator validation should call `malloc`/`free` or repeated `sbrk` increments near the linker-defined heap limit and confirm `ENOMEM` behavior.
- Time validation should compare `time`, `gettimeofday`, and unsupported `times` behavior under the simulator.

## File-Specific Notes
- The file mentions operation constants `SYS_read`, `SYS_lseek`, `SYS_write`, `SYS_open`, `SYS_close`, `SYS_exit`.
- Notable implementation tokens are `int   #10`, `int    #10`, `SYS_`, `__stack`.
- Source comments identify the component as: FR30 system call emulation code

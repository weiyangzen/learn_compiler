# Research: sources/newlib-cygwin/libgloss/epiphany/lseek.c

## Purpose
Provides epiphany libgloss runtime support for implements `__attribute__`; moves a host-side file descriptor offset or reports non-seekability. The file is 48 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__attribute__`, `_lseek`.
- Included interfaces: `<syscall.h>`, `<sys/types.h>`, `"epiphany-syscalls.h"`.

## Control flow
- Epiphany wrappers are thin calls into trap helpers; the helpers bind arguments to fixed registers, execute a trap instruction, and copy the trap-reported error into `errno`.

## Dependencies
- Direct includes are `<syscall.h>`, `<sys/types.h>`, `"epiphany-syscalls.h"`.
- Referenced syscall/host operation constants include `SYS_lseek`.
- Runtime/link dependencies: global `errno` and newlib error reporting, Epiphany trap helper declarations.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.
- Epiphany functions are placed in the `libgloss_epiphany` section, which lets linker scripts keep or arrange syscall stubs separately.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `SYS_lseek`.
- Notable implementation tokens are `asm_syscall`, `errno`, `SYS_`.
- Source comments identify the component as: EPIPHANY implementation of _lseek ()

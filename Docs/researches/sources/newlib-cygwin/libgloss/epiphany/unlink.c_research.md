# Research: sources/newlib-cygwin/libgloss/epiphany/unlink.c

## Purpose
Provides epiphany libgloss runtime support for implements `__attribute__`; removes a host-side pathname. The file is 54 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__attribute__`, `_unlink`.
- Included interfaces: `<unistd.h>`, `<syscall.h>`, `"epiphany-syscalls.h"`.

## Control flow
- Epiphany wrappers are thin calls into trap helpers; the helpers bind arguments to fixed registers, execute a trap instruction, and copy the trap-reported error into `errno`.

## Dependencies
- Direct includes are `<unistd.h>`, `<syscall.h>`, `"epiphany-syscalls.h"`.
- Referenced syscall/host operation constants include `SYS_unlink`.
- Runtime/link dependencies: global `errno` and newlib error reporting, Epiphany trap helper declarations.

## Integration points
- Integrated through newlib's low-level syscall hooks; higher-level libc routines such as stdio, malloc, time, and process APIs resolve to these symbols when this BSP is linked.
- Epiphany functions are placed in the `libgloss_epiphany` section, which lets linker scripts keep or arrange syscall stubs separately.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `SYS_unlink`.
- Notable implementation tokens are `asm_syscall`, `trap`, `errno`, `SYS_`.
- Source comments identify the component as: EPIPHANY implementation of _unlink () Call an assembly function which will generate a system call trap. Either

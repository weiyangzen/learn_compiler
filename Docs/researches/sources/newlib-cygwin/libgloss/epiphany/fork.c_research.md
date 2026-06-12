# Research: sources/newlib-cygwin/libgloss/epiphany/fork.c

## Purpose
Provides epiphany libgloss runtime support for implements `__attribute__`; reports that process creation is unsupported. The file is 52 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__attribute__`, `_fork`.
- Included interfaces: `<errno.h>`, `<sys/types.h>`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `<errno.h>`, `<sys/types.h>`.
- Runtime/link dependencies: global `errno` and newlib error reporting.

## Integration points
- Integrated as a epiphany support object alongside startup and syscall objects in the libgloss BSP library.
- Epiphany functions are placed in the `libgloss_epiphany` section, which lets linker scripts keep or arrange syscall stubs separately.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `errno`, `ENOSYS`.
- Source comments identify the component as: EPIPHANY implementation of _fork () This is a minimal implementation, which always fails, since we have no

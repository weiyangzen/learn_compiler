# Research: sources/newlib-cygwin/libgloss/crx/_exit.c

## Purpose
Provides crx libgloss runtime support for terminates the program through the simulator/host exit path. The file is 23 lines and belongs to the `crx` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `_exit`.
- Included interfaces: `<stdlib.h>`, `<sys/syscall.h>`.

## Control flow
- The wrapper loads its arguments according to the C ABI and delegates to `HOST_SERVICE(...)`, which transfers control to the CRX host-service/debugger mechanism.

## Dependencies
- Direct includes are `<stdlib.h>`, `<sys/syscall.h>`.
- Referenced syscall/host operation constants include `SVC_EOP`.
- Runtime/link dependencies: CRX `HOST_SERVICE` macro.

## Integration points
- Integrated as a crx support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The actual return path is hidden in the `HOST_SERVICE` macro; wrappers with missing explicit `return` statements rely on macro control flow and compiler assumptions.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `SVC_EOP`.
- Notable implementation tokens are `HOST_SERVICE`, `SVC_`.
- Source comments identify the component as: _exit.c -- Implementation of the low-level _exit() routine

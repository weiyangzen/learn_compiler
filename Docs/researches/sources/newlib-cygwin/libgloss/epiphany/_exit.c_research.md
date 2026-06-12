# Research: sources/newlib-cygwin/libgloss/epiphany/_exit.c

## Purpose
Provides epiphany libgloss runtime support for implements `__attribute__`; terminates the program through the simulator/host exit path. The file is 46 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `__attribute__`, `_exit`.
- Included interfaces: `"epiphany-syscalls.h"`.

## Control flow
- Epiphany wrappers are thin calls into trap helpers; the helpers bind arguments to fixed registers, execute a trap instruction, and copy the trap-reported error into `errno`.

## Dependencies
- Direct includes are `"epiphany-syscalls.h"`.

## Integration points
- Integrated as a epiphany support object alongside startup and syscall objects in the libgloss BSP library.
- Epiphany functions are placed in the `libgloss_epiphany` section, which lets linker scripts keep or arrange syscall stubs separately.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `asm_exit`.
- Source comments identify the component as: EPIPHANY implementation of _exit () This is the interface to the CGEN simulation.

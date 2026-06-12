# Research: sources/newlib-cygwin/libgloss/epiphany/_exit.S

## Purpose
# EPIPHANY implementation of _exit () trap    #3              ; exit The file is 35 lines and belongs to the `epiphany` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `__exit`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- No external source was inspected; dependencies are limited to the object/linker contract implied by this file and the architecture BSP build.

## Integration points
- Integrated as a epiphany support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Notable implementation tokens are `trap`.
- Source comments identify the component as: # EPIPHANY implementation of _exit () trap    #3              ; exit

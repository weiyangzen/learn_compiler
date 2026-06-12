# Research: sources/newlib-cygwin/libgloss/ft32/sim-exit.S

## Purpose
sim-exit.S -- _exit interface for FT32 simulator The file is 34 lines and belongs to the `ft32` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_exit`.
- Included interfaces: `"syscall.h"`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"syscall.h"`.
- Referenced syscall/host operation constants include `SYS_exit`.

## Integration points
- Integrated as a ft32 support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `SYS_exit`.
- Notable implementation tokens are `SYS_`.
- Source comments identify the component as: sim-exit.S -- _exit interface for FT32 simulator

# Research: sources/newlib-cygwin/libgloss/ft32/sim-unlink.S

## Purpose
sim-unlink.S -- write interface for FT32 simulator The file is 37 lines and belongs to the `ft32` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_unlink`, `unlink`, `_link`, `link`.
- Included interfaces: `"syscall.h"`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"syscall.h"`.

## Integration points
- Integrated as a ft32 support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- The main risk is accidental drift from the architecture ABI or from the sibling build objects that expect these names and sections.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- Source comments identify the component as: sim-unlink.S -- write interface for FT32 simulator

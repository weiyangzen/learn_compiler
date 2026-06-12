# Research: sources/newlib-cygwin/libgloss/frv/sim-unlink.S

## Purpose
sim-unlink.S -- write interface for frv simulator The file is 40 lines and belongs to the `frv` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_unlink`, `unlink`, `EXT`.
- Included interfaces: `<frv-asm.h>`, `"syscall.h"`.

## Control flow
- FR-V/FT32 simulator veneers load a syscall number and execute the simulator trap instruction, then return with the result in the ABI result register.

## Dependencies
- Direct includes are `<frv-asm.h>`, `"syscall.h"`.
- Referenced syscall/host operation constants include `SYS_unlink`.
- Runtime/link dependencies: global `errno` and newlib error reporting.

## Integration points
- Integrated as a frv support object alongside startup and syscall objects in the libgloss BSP library.

## Risks
- Error reporting must preserve newlib expectations for `errno`; returning host error codes directly would break callers.
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.

## Test/build signals
- No standalone unit test is implied; the practical signal is successful architecture libgloss build plus simulator execution of a small libc-using program.

## File-Specific Notes
- The file mentions operation constants `SYS_unlink`.
- Notable implementation tokens are `tira`, `errno`, `SYS_`.
- Source comments identify the component as: sim-unlink.S -- write interface for frv simulator

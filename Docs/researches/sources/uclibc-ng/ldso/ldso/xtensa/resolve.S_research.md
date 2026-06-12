# Research: sources/uclibc-ng/ldso/ldso/xtensa/resolve.S

## Purpose
Provides the Xtensa lazy-binding trampoline `_dl_linux_resolve` for both windowed and call0 ABIs. It calls the C resolver and transfers execution to the resolved function while respecting ABI-specific frame handling.

## Important APIs/Data Structures
Exports `_dl_linux_resolve`, references `_dl_linux_resolver`, uses `MIN_FRAME_SIZE`, and selects instruction-field offsets by endian macro. Windowed ABI code reads the target function `ENTRY` instruction to compute frame adjustment; call0 ABI code explicitly saves argument registers.

## Control Flow
Windowed ABI calls the resolver, extracts the target frame size, adjusts `sp`, skips past the target `ENTRY`, and jumps. Call0 ABI reserves a stack frame, saves incoming registers, moves resolver arguments to `a2/a3`, calls `_dl_linux_resolver`, restores arguments, and jumps to the resolved target.

## Dependencies
Depends on Xtensa ABI mode macros, endian macros, target instruction encoding, and the resolver implementation in `xtensa/elfinterp.c`.

## Integration Points
Used by Xtensa GOT/PLT setup from `xtensa/dl-sysdep.h` and by libdl's architecture resolver object.

## Risks
ABI-mode divergence is the main risk. Windowed ABI frame-size extraction depends on instruction encoding, while call0 correctness depends on saving all argument registers that the original call expects.

## Test/Build Signals
Build both supported ABI modes. Runtime tests should exercise first-call lazy binding with functions taking multiple arguments and, for windowed ABI, functions with nontrivial frame sizes.

# Research: sources/newlib-cygwin/libgloss/microblaze/crt1.S

## Purpose
MicroBlaze startup for images downloaded and executed with XMDSTUB.

## Important APIs/Data Structures
Exports `_start` and `_exit`, and defines exception/interrupt vector branches except reset.

## Control Flow
Sets data anchors and stack, calls `_crtinit`, then `exit`. `_exit` moves the return code and executes `brki r16, 0x4` to return to XMDSTUB.

## Dependencies
Depends on `_crtinit`, handlers, XMDSTUB breakpoint hook, and linker symbols.

## Integration Points
Used for debug/download workflows where reset is managed externally.

## Risks
The XMDSTUB breakpoint convention must be present; otherwise `_exit` may trap unexpectedly.

## Test/Build Signals
Under XMDSTUB, program exit should return control with the result code.

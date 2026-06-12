# Research: sources/newlib-cygwin/libgloss/m68k/fido-hosted.S

## Purpose

Implements the Fido semihosting entry point for hosted I/O.

## Important APIs and Data Structures

Exports `__hosted`. Moves arguments into `d0`/`d1`, emits aligned `nop; bkpt #0; 0x4e7bf000`, and returns after host handling.

## Control Flow

The function builds a frame, marshals request code and argument pointer, triggers the debugger breakpoint semihosting sequence, then unwinds and returns.

## Dependencies

Depends on the m68k semihosting protocol for non-ColdFire processors and a debugger that recognizes the sentinel after `bkpt #0`.

## Integration Points

Used by hosted `io-*.c` wrappers when linked for Fido or other non-ColdFire m68k hosted modes.

## Risks

Without semihosting support, `bkpt #0` behaves as a normal breakpoint. The sentinel placement is part of the ABI.

## Test and Build Signals

Signals include hosted file requests being serviced by GDB/simulator and parameter buffers updated on return.

# Research: sources/newlib-cygwin/libgloss/m68k/cf-hosted.S

## Purpose

Implements the ColdFire board-specific semihosting entry point used by hosted I/O wrappers.

## Important APIs and Data Structures

Exports `__hosted`. It loads function code and parameter pointer from the stack into `d0` and `d1`, then emits aligned `nop; halt; 0x4e7bf000` sentinel sequence.

## Control Flow

The function creates a frame, marshals its two arguments into registers, triggers the debugger/simulator semihosting trap, restores the frame, and returns with any parameter block modifications already made by the host.

## Dependencies

Depends on the m68k semihosting protocol and a debugger/simulator that recognizes the sentinel and skips it on resume.

## Integration Points

Called by hosted variants of `io-*.c`; built into `libhosted.a`/ColdFire hosted crt combinations.

## Risks

A non-semihosting environment will treat `halt` as a real stop. The sentinel must remain immediately after the trigger instruction for host recognition.

## Test and Build Signals

Signals include hosted file I/O requests reaching GDB/simulator and all `HOSTED_*` calls returning through modified parameter blocks.

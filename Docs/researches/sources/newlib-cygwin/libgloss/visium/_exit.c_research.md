# Research: sources/newlib-cygwin/libgloss/visium/_exit.c

## Purpose

This serial Visium `_exit` implementation terminates execution with the architecture `stop` instruction.

## Important APIs/Data Structures

- Entry point: `_exit(int code)` marked `__noreturn__`.
- Emits `stop 0, code & 0xff`.
- Falls into an infinite loop if control returns.

## Control Flow

`_exit` masks the status to one byte, executes `stop`, then loops forever as a defensive noreturn path.

## Dependencies

It depends only on Visium inline assembly support.

## Integration Points

`libserial.a` uses this version; hosted `libsim.a`/`libdebug.a` get `_exit` through `syscalls.c`.

## Risks

Only the low eight bits of the status are preserved. If `stop` is ignored, the program spins.

## Test/Build Signals

A serial-runtime smoke test should observe the processor/simulator stopping with the requested low-byte status.

# Research: sources/newlib-cygwin/libgloss/pru/print.c

## Purpose
PRU-specific string printer that emits a NUL-terminated string through `outbyte`.

## Important APIs/Data Structures
Exports `_print(char *ptr)` and consumes `outbyte`.

## Control Flow
Iterates over each character until NUL and emits it sequentially.

## Dependencies
Depends on PRU `outbyte` and the `_write` path under it.

## Integration Points
Called by PRU diagnostic helpers such as `_putnum`.

## Risks
No length limit or write-error reporting; malformed strings can hang or overrun readable memory.

## Test/Build Signals
Visible PRU console strings and successful `_putnum` output are useful signals.

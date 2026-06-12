# Research: sources/newlib-cygwin/libgloss/mcore/print.c

## Purpose
Raw string print helper for MCore.

## Important APIs/Data Structures
`_print(char *ptr)`, external `outbyte`.

## Control Flow
Walks a NUL-terminated string and emits each byte with `outbyte`.

## Dependencies
`glue.h` and a board-specific `outbyte` provider.

## Integration Points
Used by diagnostic helpers and `putnum`-style output.

## Risks
No null pointer guard or buffering; output can hang if `outbyte` blocks.

## Test/Build Signals
Runtime signal is byte-by-byte console output.

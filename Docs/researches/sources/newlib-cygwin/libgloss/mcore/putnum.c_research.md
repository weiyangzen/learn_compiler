# Research: sources/newlib-cygwin/libgloss/mcore/putnum.c

## Purpose
Hexadecimal number printer.

## Important APIs/Data Structures
`_putnum(unsigned int num)`, local 9-byte buffer.

## Control Flow
Converts eight nibbles to lowercase hexadecimal characters and calls `print`.

## Dependencies
`glue.h` and external `print`.

## Integration Points
Gives low-level diagnostics a dependency-light numeric output path.

## Risks
Always prints 32 bits with leading zeroes and uses an external `print` symbol name that must resolve.

## Test/Build Signals
Runtime signal is fixed-width hex text.

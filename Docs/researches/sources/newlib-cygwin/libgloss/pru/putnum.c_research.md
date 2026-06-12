# Research: sources/newlib-cygwin/libgloss/pru/putnum.c

## Purpose
PRU hexadecimal number printer for low-level diagnostics.

## Important APIs/Data Structures
Exports `_putnum(unsigned int num)`, uses a 9-byte buffer, and calls `_print`.

## Control Flow
Formats eight hex nibbles from the input into ASCII and prints the resulting fixed-width string.

## Dependencies
Depends on PRU `_print` and `outbyte`.

## Integration Points
Included in PRU `libgloss.a` for compact numeric diagnostics.

## Risks
Fixed 32-bit formatting may not match wider integer or pointer diagnostics.

## Test/Build Signals
Expected eight-digit hex output on PRU console validates behavior.

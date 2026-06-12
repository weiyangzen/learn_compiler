# Research: sources/yasm/libyasm/tests/data-rawvalue.asm

## Purpose

`data-rawvalue.asm` checks raw data emission when a label value appears among literal doubleword values.

## Important APIs/Data Structures

The fixture defines label `x`, emits `db 0`, then emits `dd 0,x,0`.

## Control Flow

Assembly creates a symbol at the first byte, emits one byte, then emits three doublewords where the middle value is the address/value of `x`.

## Dependencies

It depends on symbol definition, raw value encoding, relocation-or-absolute value handling for binary output, and data directive parsing.

## Integration Points

The fixture runs through the binary comparison harness and exercises the same value code used by data bytecode generation.

## Risks

Incorrect treatment of the symbol as relocatable or wrong section-relative value would alter the middle doubleword.

## Test and Build Signals

The expected `.hex` file should match one initial byte and three little-endian doublewords with `x` resolved appropriately.

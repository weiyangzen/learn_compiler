# Research: sources/yasm/libyasm/tests/leb128_test.c

## Purpose

`leb128_test.c` validates signed and unsigned LEB128 sizing, encoding, and decoding for Yasm integer numbers.

## Important APIs/Data Structures

The test includes `libyasm/intnum.c` directly. `Test_Entry` stores signedness, negation flag, hex input, expected encoded size, and expected byte sequence.

## Control Flow

`main()` boots bit vectors and initializes intnum support. For each table entry it runs an output test using `yasm_intnum_size_leb128()` and `yasm_intnum_get_leb128()`, then an input test using `yasm_intnum_create_leb128()` and equality comparison against the original value.

## Dependencies

It depends on intnum and bit-vector internals, standard C headers, and `Makefile.inc` linking.

## Integration Points

LEB128 encoding is used by object/debug formats that need compact integer encodings.

## Risks

Signed boundary values such as `0x7f`, `0x80`, and negative values are easy to encode with the wrong continuation/sign bit. The direct include of `intnum.c` makes the test sensitive to internal build assumptions.

## Test and Build Signals

Success prints `Test leb128_test: ... 100%` across twice the number of table entries because each case has encode and decode checks.

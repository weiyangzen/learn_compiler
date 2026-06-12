# Research: sources/yasm/libyasm/tests/floatnum_test.c

## Purpose

`floatnum_test.c` validates parsing and binary emission of Yasm floating-point numbers for 32-bit, 64-bit, and 80-bit formats.

## Important APIs/Data Structures

It includes `libyasm/floatnum.c` directly to inspect internals. `Init_Entry` stores ASCII input, expected internal mantissa/exponent/sign/flags, expected return codes, and expected byte outputs for single, double, and extended encodings.

## Control Flow

`main()` boots bit vectors, initializes float support, then runs eight test families. Creation tests parse ASCII strings and compare internal representation. Get tests manually load internal representation, call `yasm_floatnum_get_sized()` for 32/64/80-bit output, and compare bytes and return codes.

## Dependencies

The test depends on standard C headers, `floatnum.c`, bit-vector support, and `Makefile.inc` linking against libyasm infrastructure.

## Integration Points

Floating constants in assembly source rely on the same parser and output paths tested here.

## Risks

The test intentionally compares internal mantissa bytes except the first byte; internal representation changes may require coordinated expected-data updates. Edge cases cover overflow/underflow return codes, so rounding changes are high risk.

## Test and Build Signals

Success prints `Test floatnum_test: ... +8-0/8 100%`. Failures identify the test family and whether parsing or output bytes were wrong.

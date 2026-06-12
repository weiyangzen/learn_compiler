# Research: sources/yasm/libyasm/tests/bitvect_test.c

## Purpose

`bitvect_test.c` is a small C unit test for bit-vector initialization and octal string conversion into an 80-bit vector.

## Important APIs/Data Structures

It uses `BitVector_Boot()`, `BitVector_Create()`, `BitVector_Destroy()`, `BitVector_from_Oct()`, and `BitVector_Block_Read()`. Test cases are stored in `Val` records containing an ASCII octal string and expected 10-byte little-endian result.

## Control Flow

`main()` runs three tests: boot, small octal numbers, and larger octal numbers. Numeric tests allocate one 80-bit vector, convert each string, read back the raw block, compare all 10 bytes, and print TAP-like dot/failure output.

## Dependencies

The test includes standard C headers, `util.h`, and `libyasm/bitvect.h`; it links against `libyasm.a` via `Makefile.inc`.

## Integration Points

It validates a low-level numeric backend used by integer and floating-point code elsewhere in libyasm.

## Risks

The expected byte order is little-endian block order; changes to `BitVector_Block_Read()` representation would break the test even if numeric value semantics remained correct.

## Test and Build Signals

Success prints `Test bitvect_test: ... +3-0/3 100%` and exits with `EXIT_SUCCESS`.

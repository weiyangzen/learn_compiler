# Research: sources/llvm-project/polly/lib/External/isl/imath/tests/bintest.c

## Purpose
`tests/bintest.c` is a small interactive test driver for imath binary serialization. It converts one decimal command-line integer into two's-complement and unsigned byte forms, then reads each form back.

## Important APIs and Data Structures
The driver uses local `mpz_t v` and `w`, a 512-byte buffer, and APIs `mp_int_read_string`, `mp_int_binary_len`, `mp_int_to_binary`, `mp_int_read_binary`, `mp_int_unsigned_len`, `mp_int_to_unsigned`, `mp_int_read_unsigned`, `mp_int_to_string`, and `mp_error_string`.

## Control Flow
`main` validates an argument, initializes two integers, parses the decimal input, prints the required two's-complement length, writes dotted byte output, reads it back, prints the decoded decimal value, then repeats the process for unsigned magnitude output and input. It clears both integers before returning.

## Dependencies
It depends on stdio, stdlib, string, and `imath.h`.

## Integration Points
This standalone test exercises the same binary APIs covered by `imdrover.c` handlers `tobin`, `readbin`, `to-uns`, and `readuns`, but with direct command-line inspection.

## Risks
The fixed 512-byte buffer truncates very large values. Unsigned conversion ignores sign by design, so negative inputs demonstrate magnitude serialization rather than signed unsigned semantics. Early returns on errors can skip clearing initialized integers.

## Test and Build Signals
Build requires `imath.c`. A successful run prints result codes, dotted decimal byte sequences, and round-tripped bracketed decimal values.

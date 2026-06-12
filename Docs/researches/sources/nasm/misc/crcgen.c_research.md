# Research: sources/nasm/misc/crcgen.c

## Purpose
Small generator that emits CRC64 lookup tables for both C and Perl from a bit-reversed polynomial supplied on the command line.

## Important APIs/Data Structures
Uses `uint64_t crctab[256]` and a simple `main`. The input polynomial is parsed with `strtoumax`; output formatting uses `PRIx64` and split 32-bit words for Perl.

## Control Flow
`main` parses `argv[1]`, iterates all 256 byte values, applies eight shift/xor rounds per entry, stores the table, then prints a C `crc64_tab` initializer followed by a Perl `@crc64_tab` initializer.

## Dependencies
Depends only on C standard headers `inttypes.h` and `stdio.h` plus the availability of `strtoumax` through included declarations in the build environment.

## Integration Points
Supports maintenance of CRC tables used by NASM hashing code and Perl perfect-hash tooling. Generated C resembles `nasmlib/crc64.c`; generated Perl feeds `phash.ph`-style consumers.

## Risks
There is no argument count validation, so running without `argv[1]` is unsafe. Polynomial correctness is entirely caller-controlled.

## Test/Build Signals
Run with a known polynomial and compare emitted table against checked-in CRC64 constants. Compiler warnings about undeclared `strtoumax` would indicate missing header coverage.

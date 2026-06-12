# Research: sources/valgrind/none/tests/s390x/srst.c

## Purpose
Tests s390x `srst` string-search behavior, including zero-length searches, bounded buffer searches, and long repeated strings requiring the overflow/retry path. It verifies returned pointer positions and condition codes.

## Important APIs/Data Structures
Global test data includes `buffer` and a long `buflong` string. Helpers `srst3(next,start,what,cc)` and `srst2(start,what,cc)` bind operands to the architected registers, execute `srst`, loop on overflow with `jo`, extract CC with `ipm`, and return the updated pointer.

## Control Flow
`main()` runs zero-length and nonzero searches for several characters, dumps one byte at the returned pointer with `dump_field`, prints CC, and finishes with a long search for `%` in `buflong`.

## Dependencies
Depends on `test.h` for `dump_field` and indirectly on `svc.h`, though this file uses libc `printf` directly through `test.h` utilities. Requires s390x inline assembly and register binding.

## Integration Points
Part of s390x string-instruction coverage. It checks Valgrind's implementation of repeated string search state updates and CC propagation.

## Risks
Pointer arithmetic deliberately uses sentinel addresses in zero-length cases; incorrect emulation may fault where hardware should not. The inline register constraints are tied to architectural operand registers and are fragile under compiler changes.

## Test/Build Signals
Passing output consists of dumped byte values and CC values matching the expected file. Build failures point to s390x assembler/register constraints; runtime failures indicate `srst` length, address, overflow, or CC defects.

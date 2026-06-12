# Research: sources/valgrind/none/tests/s390x/cvb.c

## Purpose
This file tests s390x `cvb`, converting packed decimal values in memory to 32-bit binary integers. It covers valid packed decimal digit sequences, valid positive and negative sign nibbles, and maximum/minimum in-range boundaries.

## Important APIs/Data Structures
Static arrays `valid`, `sign_code_pos`, and `sign_code_neg` define packed decimal inputs. `max` and `min` hold the largest positive and negative magnitudes excluding sign code. `dec_to_hex(unsigned long *addr)` executes `cvb`, checks that upper 32 bits of the destination register are preserved, and returns the low 32-bit signed result.

## Control Flow
`main()` iterates all sign codes for normal valid values, then separately tests maximum positive values with positive sign codes and minimum negative values with negative sign codes. Each case prints the raw packed value and converted integer.

## Dependencies
The file depends on `<assert.h>` and `<stdio.h>`. It uses s390x inline assembly with an address register constraint and a memory clobber.

## Integration Points
This is a Valgrind instruction-semantics regression for packed decimal conversion, especially the partial-register preservation behavior that can be easy to mishandle in an emulator.

## Risks
Invalid decimal digits, out-of-range values, and invalid sign codes are explicitly marked as future work and are not covered. The preservation assertions abort the process rather than printing a diagnostic.

## Test/Build Signals
Build requires `cvb` assembler support. Runtime success is normal completion with printed conversions and no assertion failures.

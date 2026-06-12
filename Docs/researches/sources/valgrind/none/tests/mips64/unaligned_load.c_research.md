# Research: sources/valgrind/none/tests/mips64/unaligned_load.c

## Purpose

`unaligned_load.c` tests pre-MIPSr6 unaligned 64-bit load reconstruction with `ldl` and `ldr`. It walks byte offsets through a static 64-bit memory pattern, performs paired unaligned loads, and prints the reconstructed word.

## Important APIs/Data Structures

- `N` is 15 and `SOLL` is 8, defining the byte-offset loop range and the size of an `unsigned long long`.
- `memSrc[]` contains 16 64-bit words with mixed values, zeros, all-ones, and negative constants.
- `outLoad` receives the assembled result from `$t1`.
- `index = (i / SOLL) % N` reports the source word region associated with the current byte offset.

## Control Flow

On ISA revisions older than 6, `main()` loops `i` from 8 through `N * SOLL - 1`. For each byte offset, inline assembly computes `memSrc + i`, clears `$t1`, executes `ldl $t1, 0($t0)` and `ldr $t1, 7($t0)`, moves `$t1` back to C, and prints the offset, source index, source word, and loaded value.

For ISA revision 6 or newer, the guarded body is omitted and the program returns zero.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Requires MIPS64 support for `daddu`, `ldl`, and `ldr`.
- Depends on compiler macro `__mips_isa_rev` to exclude instructions removed in MIPSr6.
- Uses fixed temporary registers `$t0` and `$t1`.

## Integration Points

- Integrates with MIPS64 unaligned-load expected stdout variants, including endian-specific files.
- Targets Valgrind's implementation of MIPS unaligned doubleword load merge semantics.
- The byte-walking loop stresses every intra-word alignment position across several adjacent source values.

## Risks

- Endianness materially affects `ldl`/`ldr` merge results, so expected-output selection must match target endianness.
- ISA r6 builds skip the test body, which can look like a pass without coverage.
- Pointer arithmetic is done by adding a byte count to the base address in assembly; changing `memSrc` type or alignment changes coverage.

## Test/Build Signals

- Active pre-r6 runs print one line per byte offset from 8 through 119.
- Correctness is a stdout diff against the endian-appropriate `unaligned_load.stdout.exp-*`.
- Inactive r6 runs produce no substantive stdout from this file.

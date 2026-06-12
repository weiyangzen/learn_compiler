# Research: sources/valgrind/none/tests/mips32/LoadStore.c

## Purpose
This MIPS32 test exercises store and unaligned load/store instruction behavior using inline assembly and fixed memory arrays. It focuses on byte, halfword, word, left/right partial-word, and unaligned pseudo-instruction cases.

## Important APIs/data structures
The arrays `mem`, `mem1`, and `mem2` provide initialized memory patterns. `TESTINST1` performs one inline instruction against `mem1` and `mem`, then reads back a word and prints it. `TESTINSTsw` specifically combines `swl` and `swr`. Helpers `ppMem()`, `ppMem1()`, and `ppMem0()` print and reset arrays between instruction groups.

## Control flow
`main()` prints section labels, runs many `TESTINST1` cases for `sb`, `sh`, `sw`, and, when `__mips_isa_rev < 6`, `swl`, `swr`, `ulw`, and `usw`. It prints memory snapshots after each group. The final guarded block uses `TESTINSTsw()` at multiple offsets to test paired left/right stores and resets `mem2` after each case.

## Dependencies
The file depends on MIPS register names in GCC-style inline assembly and ISA support for the tested instructions. Several instruction families are excluded for MIPS ISA revision 6 and later.

## Integration points
This is a Valgrind MIPS instruction semantics test. It exercises decoding and emulation of stores to aligned and unaligned offsets, memory byte-lane effects, and pseudo/unusual load-store instruction handling.

## Risks
The program is not portable beyond MIPS toolchains. Endianness and ISA revision affect expected outputs, so harness expectations must match the target variant.

## Test/build signals
Build success requires a MIPS32 compiler/assembler accepting the inline instructions. Runtime success is a long stdout trace of instruction names, input values, output words, and memory dumps without illegal-instruction failures.

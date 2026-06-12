# Research: sources/valgrind/none/tests/mips64/load_store_multiple.c

## Purpose
This file stress-tests multiple store forms and pseudo/unaligned store sequences against deterministic memory buffers. It focuses on `sb`, `sh`, `sw`, and pre-r6 `swl`, `swr`, `ulw`, `usw`, plus an explicit `swl`/`swr` pair used as a combined store sequence.

## Important APIs/data structures
The file defines three global buffers: `mem` with patterned source words, `mem1` with mostly zero destination words and one sentinel, and `mem2` with address-like values for the paired `swl`/`swr` scenario. `TESTINST1()` writes an immediate-loaded RT value to both `mem1` and `mem`, reads back a word at the target offset, and prints the result. `TESTINSTsw()` is pre-r6-only and executes `swl $t0, 3($t1)` followed by `swr $t0, 0($t1)`. `ppMem()`, `ppMem1()`, and `ppMem2()` print and reset buffers.

## Control flow
`main()` executes instruction sections in sequence. For each store family, it calls `TESTINST1()` with a matrix of offsets and RT values, then dumps and resets the affected buffers. The first sections for `sb`, `sh`, and `sw` are always compiled. The `swl`, `swr`, `ulw`, `usw`, and paired `swl`/`swr` sections are guarded by `__mips_isa_rev < 6`.

## Dependencies
The file includes only `stdio.h`. It does not rely on shared macro headers. Its dependencies are inline assembly support for named MIPS registers and the tested store mnemonics.

## Integration points
This test complements `load_store.c` by using hand-picked offsets and immediate values instead of systematic array walking. It is useful for checking byte-lane behavior, endian-sensitive writes, and legacy unaligned store translation in Valgrind.

## Risks
Many expected values are inherently endian-sensitive. `ppMem()` loops by fours but checks `if (i == 2)`, which is never true for its loop values, so the intended sentinel reset may not occur there. Some test lines pass an offset argument that differs from the offset embedded in the instruction string, making the printed instruction and readback offset easy to misinterpret. The pre-r6 sections depend on assembler support for legacy unaligned mnemonics.

## Test/build signals
The main signal is exact stdout after each store and memory dump. Pre-r6 expected output should include the legacy unaligned sections; r6 output should stop after the base store tests.

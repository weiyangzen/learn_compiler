# Research: sources/valgrind/none/tests/mips64/load_store_unaligned.c

## Purpose
This file tests pre-r6 MIPS64 unaligned floating-point load/store instructions `luxc1` and `suxc1`. It verifies both the loaded FPU value and the destination memory value after storing the same FPU register at the corresponding unaligned byte offset.

## Important APIs/data structures
The test defines `N` as 16 and `SOLL` as 8 bytes. `memSrc` is a 16-entry `unsigned long long` table with varied patterns, including zero, small integers, all-ones values, and mixed byte patterns. `memDst` is a zeroed 16-entry destination table. The inline assembly sequence loads from `memSrc + i` with `luxc1`, moves the FPU result to `outLoad` with `dmfc1`, then stores to `memDst + i` with `suxc1`.

## Control flow
All meaningful work is gated by `defined(__mips_hard_float)` and `__mips_isa_rev < 6`. The loop walks every byte offset from `0` to `N * SOLL - 1`. For each offset it computes `index = (i / SOLL) % N` for reporting, then prints the byte offset, source word, destination word, and loaded value.

## Dependencies
The file includes only `stdio.h`. Its operative dependencies are hard-float MIPS64 assembly support, pre-r6 instruction availability, and stable interpretation of unaligned FPU memory operations.

## Integration points
This is a narrow Valgrind regression test for unaligned FPU memory instruction semantics. It complements `fpu_load_store.c`, which covers aligned and indexed FPU loads/stores.

## Risks
The test is inactive on r6 and soft-float targets. Because each iteration writes into `memDst` without resetting the array, later outputs can reflect cumulative writes, which is likely intentional but makes localizing one failing offset harder. Endianness strongly affects byte-offset expectations. The printed `index` is word-based even though the actual operation is byte-offset-based.

## Test/build signals
The expected signal on pre-r6 hard-float MIPS64 is 128 output lines, one per byte offset, with stable loaded and stored 64-bit values. No trace is expected on r6 or soft-float configurations.

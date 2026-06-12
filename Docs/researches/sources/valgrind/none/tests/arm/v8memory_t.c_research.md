# Research: sources/valgrind/none/tests/arm/v8memory_t.c

## Purpose

`v8memory_t.c` is the Thumb-mode companion for Valgrind's ARMv8 acquire/release memory instruction tests. It covers the same data-movement and exclusive-reservation behavior as `v8memory_a.c`, but targets Thumb encodings. The test checks observable register and memory changes for acquire loads, release stores, exclusive acquire loads, failed exclusive stores after `clrex`, and successful exclusive-store sequences after matching acquire-exclusive loads.

## Important APIs and Data Structures

- `randUChar()` is a deterministic fixed-seed byte generator; `randUInt()` builds 32-bit register values from it.
- `show_block_xor()` formats memory differences between the executed buffer and an untouched copy.
- `MEM_TEST(INSN)` owns the full setup/execute/report cycle for one instruction sequence. It prepares two 128-byte aligned blocks, saves fixed register inputs in a five-word array, sets `r10` to the middle of the block, executes `INSN`, and prints XORs for memory plus `r2`, `r3`, `r6`, `r9`, and `r10`.
- The tested instruction strings use `r2`, `r3`, `r6`, and `r9` as data/status registers and `r10` as the effective address.

## Control Flow

`main()` prints a section heading for each instruction family and invokes `MEM_TEST` with literal inline-assembly snippets. The sequence is `LDA{,B,H}`, `STL{,B,H}`, `LDAEX{,B,H,D}`, failing `STLEX{,B,H,D}` after `clrex`, and succeeding `STLEX{,B,H,D}` after `ldaex*`. The doubleword success case temporarily preserves `r2/r3` through `r4/r5` around `ldaexd` so the later `stlexd` uses the original test data.

## Dependencies

The file uses standard C headers plus `tests/malloc.h` for `memalign16()`. It requires a Thumb-capable ARMv8 assembler accepting acquire/release and exclusive instructions, and it assumes 32-bit pointers/registers. The documented build line is the same as the ARM build except for `-mthumb`.

## Integration Points

The program is a Valgrind expected-output executable. Its integration surface is the trace of memory-byte deltas and register XORs, which lets the harness detect wrong access size, wrong status result, missing exclusive reservation behavior, or address-register corruption. As a Thumb build, it specifically checks decode/translation of the Thumb encodings for the same operations covered by `v8memory_a.c`.

## Risks

The test does not prove memory-ordering fence semantics, only visible data movement. Inline assembly uses fixed low/high registers, so clobber accuracy is important. The pointer-to-`UInt` conversion limits the test to 32-bit ARM. Toolchains without Thumb support for these ARMv8 mnemonics will fail at assembly time, independent of Valgrind behavior.

## Test/Build Signals

The source comment documents:

```sh
gcc -g -o v8memory_t -march=armv8-a -mfpu=crypto-neon-fp-armv8 none/tests/arm/v8memory.c -I. -Wall -mthumb
```

Successful build and exit status `0` are basic signals. The meaningful harness signal is exact stdout comparison, especially the expected distinction between failed stores after `clrex` and successful stores after `ldaex*`.

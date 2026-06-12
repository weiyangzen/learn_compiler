# Research: sources/valgrind/none/tests/amd64/avx2-1.c

## Purpose

`avx2-1.c` is a broad AMD64 AVX2 instruction regression source. It extends the AVX test pattern to 256-bit integer operations promoted from earlier SSE/AVX forms, plus instructions introduced with AVX2 such as integer broadcasts, lane insert/extract, integer permutes, variable shifts, mask moves, and gather operations.

## Important APIs and Data Structures

- Defines local scalar aliases `UChar`, `UInt`, `UWord`, and `ULong`.
- Defines a 32-byte `YMM` union and a `Block` containing four YMM vectors plus one `ULong`.
- Provides local helper functions `showYMM()`, `showBlock()`, `randUChar()`, and `randBlock()`.
- Defines its own `GEN_test_RandM`, `GEN_test_Ronly`, `GEN_test_Monly`, `DO_N`, and `DO_D` macros, similar to `avx_tests.h` but using `%rax` as the memory base in the generated memory form.
- Generated tests cover promoted 256-bit vector integer instructions, AVX2 lane and permute instructions, integer broadcasts, `VPBLENDD`, variable shifts, `VPMASKMOV*`, and many `VGATHER*`/`VPGATHER*` forms.

## Control Flow

Each `GEN_test_*` invocation expands into a noinline `test_<name>()` function. A generated test allocates aligned block storage, prints the register-form test state, loads the block into `%ymm6` through `%ymm9` and `%r14`, runs the register assembly form, stores outputs, then repeats with the memory-form assembly using `%rax` as the base pointer. `GEN_test_Ronly` and `GEN_test_Monly` keep the same harness but leave the unused form empty.

`main()` calls `DO_D()` for every generated test in a long fixed sequence. The default iteration count is three. Gather tests are regular `DO_D()` calls but their inline assembly is register-only from the harness perspective because they manage their own addressing operands inside the provided register set.

## Dependencies

The source includes standard I/O, allocation, and assertion headers plus `tests/malloc.h` for `memalign32()`. It requires GNU C inline assembly and an AMD64 compiler/assembler that supports AVX2 mnemonics. Runtime execution requires hardware or an emulator/Valgrind path capable of decoding and executing the relevant AVX2 instructions.

## Integration Points

This file is self-contained rather than using `avx_tests.h`, but it mirrors the same block-printing and macro-generated test style. It integrates with the Valgrind AMD64 instruction regression suite through deterministic stdout: instruction behavior is represented as printed before/after block states for both register and memory operands.

## Risks

- The local harness differs subtly from `avx_tests.h` by using `%rax` for memory operands, so instruction templates copied between files can be wrong if the base register is not adjusted.
- Gather and mask-move instructions have complex memory and mask side effects; the inline templates must keep all touched registers in the clobber list and must preserve deterministic memory contents.
- AVX2 availability is mandatory. On non-AVX2 hosts, failures will look like build errors or illegal instructions rather than semantic regressions.
- Floating or integer lane-order mistakes can be hard to diagnose because output is a raw hex dump of the whole block.

## Test and Build Signals

Expected signals are successful compilation with AVX2 assembler support and deterministic stdout for every named `*_256`, AVX2-only, mask, and gather test. Differences in stdout are the main semantic signal. Build failures around mnemonics, illegal-instruction failures, or missing aligned allocation support indicate environmental or integration problems.

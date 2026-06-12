# Research: sources/valgrind/none/tests/arm/v8memory_a.c

## Purpose

`v8memory_a.c` is an ARM-mode Valgrind test for ARMv8 acquire/release and exclusive memory instructions in 32-bit ARM state. It verifies observable data movement for `lda`, `ldab`, `ldah`, `stl`, `stlb`, `stlh`, `ldaex*`, and `stlex*` forms. The file explicitly notes a limitation: it cannot verify the relative placement or presence of required memory fences, only the load/store data effects and reservation success/failure signals.

## Important APIs and Data Structures

- `randUChar()` and `randUInt()` generate deterministic byte and word inputs from seed `90210`.
- `show_block_xor()` prints byte-wise differences between the mutated memory block and its original copy, using `..` for unchanged bytes.
- `MEM_TEST(INSN)` is the central macro. It allocates two aligned 128-byte buffers, initializes a five-word register save block for `r2`, `r3`, `r6`, `r9`, and `r10`, points `r10` at the middle of the first buffer, executes the supplied instruction sequence, stores the registers back, and prints memory/register XORs.
- `memalign16()` and `free()` manage aligned test buffers.

## Control Flow

`main()` is a sequence of labeled groups. It first tests acquire loads (`LDA{,B,H}`), then release stores (`STL{,B,H}`), then exclusive acquire loads (`LDAEX{,B,H,D}`). It then runs `STLEX{,B,H,D}` after `clrex` to confirm failed stores report a missing reservation, followed by `ldaex*` plus `stlex*` pairs expected to succeed.

Each `MEM_TEST` call creates fresh deterministic memory and register state. Inline assembly loads the saved words into fixed ARM registers, executes the test instruction sequence using `r10` as the effective address, stores the registers back, and prints exactly which memory bytes and registers changed relative to the untouched copy.

## Dependencies

The file uses standard headers for printing, `memalign` declarations, `memset`, assertions, and project-local `tests/malloc.h`. It requires a 32-bit ARM compiler/assembler supporting ARMv8 acquire/release and exclusive mnemonics, plus ARM-mode compilation. The documented build uses `-march=armv8-a -mfpu=crypto-neon-fp-armv8 -I. -Wall -marm`.

## Integration Points

This test integrates with Valgrind through stdout comparison in `none/tests/arm`. It directly stresses instruction translation for memory access width, register side effects, exclusive monitor handling, `clrex`, and success status values written by `stlex*`. The `_a` variant exercises ARM instruction encodings and pairs with the Thumb variant for the same semantic cases.

## Risks

The source casts a pointer to `UInt` for `r10`, which assumes a 32-bit ARM address model. It intentionally does not validate ordering/fence semantics, so a translator could pass this test while still mishandling barriers. The inline assembly uses fixed registers and clobbers; compiler ABI changes or missing clobbers could corrupt the test. Expected-output stability depends on deterministic allocation alignment and the fixed PRNG sequence.

## Test/Build Signals

The source documents:

```sh
gcc -g -o v8memory_a -march=armv8-a -mfpu=crypto-neon-fp-armv8 none/tests/arm/v8memory.c -I. -Wall -marm
```

Pass signals are successful assembly, exit status `0`, and stdout matching the ARM expected file. The failure group should show no store data movement but should reflect the status register result, while the success group should show the expected changed memory bytes and status.

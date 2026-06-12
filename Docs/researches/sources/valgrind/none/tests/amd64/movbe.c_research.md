# Research: sources/valgrind/none/tests/amd64/movbe.c

## Purpose

This test validates amd64 `movbe` load and store behavior for 16-, 32-, and 64-bit widths. It verifies byte reversal between registers and unaligned memory.

## Important APIs/Data Structures

The file defines fixed-width-ish aliases (`UChar`, `UInt`, `UWord`, `ULong`) and a `Block` struct containing 40 bytes. `showBlock` prints all bytes, `randUChar` implements a deterministic linear-congruential byte generator, and `randBlock` fills a block.

The macro `GEN_test_Monly` generates noinline test functions. Each function allocates a 32-byte-aligned `Block` with `memalign32`, fills it, prints the before image, sets `%rax` to `b + 16`, loads `%r9` from `b + 24`, executes a supplied `movbe` instruction using `1(%rax)`, stores `%r9` back to `b + 32`, prints the after image, and frees the block.

## Control Flow

`main` calls six generated tests in order: register-to-memory widths 64, 32, and 16, followed by memory-to-register widths 64, 32, and 16. Each test is independent and prints the block state before and after the instruction.

## Dependencies

The file depends on `<stdio.h>`, `<stdlib.h>`, `<assert.h>`, `tests/malloc.h` for `memalign32`, GNU inline assembly, and assembler/CPU support for `movbe`.

## Integration Points

It integrates with Valgrind's amd64 executable tests and expected stdout. The use of deterministic pseudo-random blocks gives stable byte-level output while exercising unaligned memory at `b + 17`.

## Risks

The main risks are reversed operand direction, wrong byte-swap width, and incorrect handling of unaligned memory. For 32-bit register loads, upper-register clearing semantics can affect the stored `%r9` value at `b + 32`. The test relies on deterministic allocation alignment and pseudo-random generation for stable expected output.

## Test/Build Signals

A passing run prints six named sections with matching before/after byte strings. Store-form failures show corruption around offset `17`; load-form failures show incorrect bytes written at offset `32` after `%r9` is saved.

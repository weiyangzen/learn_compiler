# Research: sources/valgrind/none/tests/amd64/lzcnt64.c

## Purpose

This C test validates amd64 `lzcnt` instruction semantics for 64-, 32-, and 16-bit operands, including destination preservation/truncation and status flags.

## Important APIs/Data Structures

The file defines `ULong` and `UInt` aliases and three noinline helpers: `do_lzcnt64`, `do_lzcnt32`, and `do_lzcnt16`. Each helper builds a three-quadword stack block containing input, result, and flags. Inline assembly initializes `%r11` to `0x5555555555555555`, performs `lzcntq`, `lzcntl`, or `lzcntw` from memory into `%r11`, stores the full `%r11`, captures flags with `pushfq`/`popq`, and returns `flags & 0x8d5`.

## Control Flow

`main` runs three loops over the same decreasing pseudo-random-ish `ULong` sequence. Each loop calls the width-specific helper, prints the input, result, and masked flags, stops when the input reaches zero, and updates the input using shifts plus division by `17`.

## Dependencies

The file depends on `<stdio.h>`, GCC inline assembly, amd64 `lzcnt` support, and correct memory clobber/condition-code modeling. The large temporary stack subtraction in the assembly helps keep the test away from red-zone or nearby stack artifacts.

## Integration Points

This executable integrates with Valgrind's amd64 instruction tests and expected stdout. It exercises decoder/translator support for the LZCNT extension and checks both memory-source loads and partial-register destination behavior.

## Risks

`lzcnt` can be confused with `bsr` on unsupported hardware or in decoders because of opcode overlap. Partial-width writes to `%r11d` and `%r11w` are important: 32-bit writes clear upper bits, while 16-bit writes preserve the surrounding bits from the sentinel. Flag results for zero and nonzero inputs are also high risk.

## Test/Build Signals

The output contains deterministic lines for `lzcntq`, `lzcntl`, and `lzcntw`, each showing input, full stored result, and masked flags. Mismatches in upper bits isolate destination-width behavior; mismatches only in the final hex flag field isolate condition-code handling.

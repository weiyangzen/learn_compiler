# Research: sources/valgrind/none/tests/ppc32/mcrfs.c

## Purpose

`mcrfs.c` tests the PowerPC `mcrfs` instruction, which moves a floating-point status/control register field into a condition-register field. It checks how FPSCR field 7 values map into CR field 1 under different initial CR states.

## Important APIs and Data Structures

- `UInt` is a local unsigned integer alias.
- `set_fpscr(UInt x)` builds a doubleword in a two-element `UInt` array, loads it into `f0`, and uses `mtfsf 255,f0` to write FPSCR.
- `main` uses local `r` to receive `mfcr` output after each `mcrfs` execution.

## Control Flow

`main` has two loops over `i = 0..15`. Each iteration sets FPSCR to `i`, initializes CR to either `0` in the first loop or `-1` in the second loop, executes `mcrfs 1,7`, reads CR with `mfcr`, and prints the mapping from input nibble to resulting CR word.

## Dependencies

- `<stdio.h>`.
- GCC inline assembly with PPC floating-point register clobbers.
- PPC assembler support for `lfd`, `mtfsf`, `mtcr`, `mcrfs`, and `mfcr`.

## Integration Points

The file is a standalone Valgrind PPC floating-point status test. Its output provides a compact matrix showing whether `mcrfs` both transfers the selected FPSCR bits and interacts correctly with an initially clear or full CR.

## Risks

- The exact memory layout used in `set_fpscr` assumes the desired FPSCR bits are represented by `d[1]` in the loaded doubleword.
- FPSCR behavior can be sensitive to floating-point environment and architecture details.
- The test only varies low 4-bit values, targeting a focused field-transfer signal rather than full FPSCR coverage.

## Test and Build Signals

Successful execution prints 32 lines of the form `0x<fpscr-nibble> -> 0x<cr>`. The first 16 lines start from a zeroed CR, and the second 16 start from an all-ones CR, making field replacement behavior visible.

# Research: sources/valgrind/none/tests/x86/movbe.c

## Purpose

`movbe.c` tests the x86 `movbe` instruction in 16-bit and 32-bit memory/register directions. It verifies byte-swapping loads and stores using deterministic pseudo-random memory blocks around an intentionally unaligned address.

## Important APIs/Data Structures

The file defines byte and word typedefs, `typedef struct { UChar cs[40]; } Block`, `showBlock`, `randUChar`, `randBlock`, and the macro `GEN_test_Monly`. The macro creates noinline test functions for each instruction form: `MOVBE_RtoM_32`, `MOVBE_RtoM_16`, `MOVBE_MtoR_32`, and `MOVBE_MtoR_16`.

## Control Flow

Each generated test allocates a 32-byte-aligned `Block` with `memalign32`, fills it pseudo-randomly, prints the before bytes, points `%eax` at `b + 16`, loads `%esi` from `b + 24`, executes the supplied `movbe` form at `1(%eax)`, stores `%esi` back at `b + 32`, prints the after bytes, and frees the block. `main` runs all four generated tests.

## Dependencies

The file depends on `<stdio.h>`, `<stdlib.h>`, `<assert.h>`, `tests/malloc.h` for `memalign32`, GCC inline assembly, and assembler/CPU support for `movbe`. The source uses `free` for memory returned by the test allocator.

## Integration Points

It integrates with Valgrind's decoder and memory-operation modeling for `movbe`, including unaligned memory access, byte swapping, and register partial-width writes. The printed byte blocks serve as golden-output comparison material.

## Risks

Risks include unavailable `movbe` support on older hosts, assembler syntax differences for `movbel`/`movbew`, incorrect unaligned access handling, and partial-register effects for the 16-bit memory-to-register case where only `%si` is written before `%esi` is stored.

## Test/Build Signals

Good signals are successful assembly of all four forms and stable before/after hex dumps. Correct output should show byte-swapped memory writes or byte-swapped register values reflected in the final block dump.

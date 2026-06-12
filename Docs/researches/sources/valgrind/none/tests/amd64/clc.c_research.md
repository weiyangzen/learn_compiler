# Research: sources/valgrind/none/tests/amd64/clc.c

## Purpose

This file verifies amd64 carry-flag manipulation instructions: `clc`, `stc`, and `cmc`. It initializes selected EFLAGS bits, executes one instruction, reads flags back, masks the result, and prints deterministic hex output.

## Important APIs/Data Structures

- `typedef unsigned long long int ULong` is the flag storage type.
- `do_clc()` initializes flags from `0x8d5`, executes `clc`, and returns `pushfq` output.
- `do_stc()` clears flags, executes `stc`, and returns the resulting flags.
- `do_cmc()` clears flags, sets carry with `stc`, complements it with `cmc`, and returns flags.
- `main()` masks each result with `0x8d5` before printing.

## Control Flow

`main()` calls the three helpers in fixed order. Each helper uses `pushq`/`popfq` to set the flag state, performs the instruction under test, then uses `pushfq`/`popq` to move EFLAGS into a C variable. The printed values compare only the bits relevant to the test mask.

## Dependencies

- Includes `<stdio.h>`.
- Requires GNU C inline assembly and amd64 flag-stack instructions.
- The inline assembly declares `"memory"` and `"cc"` clobbers to stop the compiler from assuming flag or memory stability across the assembly.

## Integration Points

- Standalone amd64 executable test.
- Targets Valgrind's condition-code state handling for simple carry-flag operations.
- Output is stable text suitable for stdout comparison.

## Risks

- `popfq` can only modify user-writable flags; reserved or privilege-controlled bits are intentionally avoided by masking.
- Any compiler or ABI issue around inline assembly constraints would corrupt the returned flag value.
- The test focuses on the carry bit and nearby status bits; it does not test interaction with every RFLAGS bit.

## Test/Build Signals

- Build signal: the source should compile as an amd64 C program with GNU inline assembly.
- Runtime signal: three lines are printed, labelled `clc`, `stc`, and `cmc`, each with a 16-digit hex value.
- Failure signal: unexpected masked flag values point at incorrect flag initialization, instruction translation, or `pushfq`/`popfq` handling.

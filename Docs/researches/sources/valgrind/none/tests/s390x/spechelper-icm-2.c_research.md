# Research: sources/valgrind/none/tests/s390x/spechelper-icm-2.c

## Purpose
Exercises Valgrind's s390x special helper handling for `icm` condition-code production across many insert-character masks and loaded byte patterns. The test validates that subsequent `brc` decisions match architectural CC meanings for zero masks, zero values, and selected bytes with or without the most significant bit set.

## Important APIs/Data Structures
The central `branch(mask, icmm, _v1)` macro emits `icm` followed by `brc`, stores whether the branch was taken in a byte, and returns that byte to C. The named test functions group expected behavior by mask/value shape: `icm_mask_0`, `icm_value_0`, one-, two-, three-, and four-byte cases with MSB set or clear.

## Control Flow
`main()` calls every scenario function. Each scenario iterates all branch masks 0 through 15, increments `ok` or `wrong` according to the expected CC mask, then prints `OK` or `FAILED`. No external oracle is used; the source encodes the expected CC-to-branch matrix inline.

## Dependencies
Uses only `<stdio.h>` plus GNU C statement expressions and s390x inline assembly. It depends on assembler support for `icm`, `brc`, `mvi`, and `bcr`, and on the compiler accepting the `Q` memory constraint.

## Integration Points
Part of the s390x `none` instruction tests and specifically targets the spechelper path where Valgrind may optimize instruction plus branch handling. Output is line-oriented status text consumed by the surrounding regression harness.

## Risks
The test is highly architecture-specific and can only build/run on s390x-capable toolchains. Because expected branch outcomes are hand-coded over a large matrix, a single incorrect expectation can look like an emulator failure. Inline assembly constraints must preserve CC and memory side effects exactly.

## Test/Build Signals
A passing run prints `OK` for each ICM scenario and no `FAILED` lines. Build success signals assembler support for `icm`; runtime failures point to CC synthesis, `brc` mask interpretation, or Valgrind spechelper integration.

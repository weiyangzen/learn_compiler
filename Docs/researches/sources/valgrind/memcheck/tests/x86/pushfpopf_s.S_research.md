# Research: sources/valgrind/memcheck/tests/x86/pushfpopf_s.S

## Purpose
This assembly file implements the core `pushfl`/`popfl` undefined-flags regression test used by `pushfpopf_c.c`.

## Important APIs and Data Structures
It exports `fooble` using Valgrind's `VG_SYM_ASM` macro. The function subtracts its second argument from the first, saves flags with `pushfl`, overwrites flags with a defined `0 + 0`, restores the old flags with `popfl`, then branches on the restored zero flag.

## Control Flow
`fooble` sets up a frame, computes a subtraction whose condition codes may be undefined, saves/restores those flags, uses `jz` to select return value `33` or `22`, tears down the frame, and returns.

## Dependencies
It depends on 32-bit x86 assembly, `tests/asm.h`, platform-specific symbol annotations, and the C driver supplying an undefined operand.

## Integration Points
Built into the `pushfpopf` executable with `pushfpopf_c.c`, it exercises VEX/Memcheck handling of flag definedness through stack saves and restores.

## Risks
Assembly syntax and symbol decoration are platform-sensitive. The expected Memcheck behavior depends on preserving undefinedness across `popfl` even after an intervening defined flag-setting instruction.

## Test/Build Signals
Passing behavior emits the expected undefined-value diagnostics and a stable printed result after filtering.

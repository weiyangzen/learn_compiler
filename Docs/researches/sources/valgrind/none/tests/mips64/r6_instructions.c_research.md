# Research: sources/valgrind/none/tests/mips64/r6_instructions.c

## Purpose

`r6_instructions.c` is a Valgrind none-test for selected MIPS64 Release 6 integer and PC-relative instructions. It exercises R6-only or R6-relevant operations using inline assembly and prints each computed result for expected-output comparison.

The file complements the narrower PC-relative test by covering 64-bit arithmetic, division/modulo, multiply-high variants, bit swap, doubleword alignment, load-PC forms, and immediate add/upper-immediate operations.

## Important APIs and Data Structures

- `mem[]` is a fixed array of 14 `unsigned long long` operands. Values include floating-looking bit patterns, all-ones low words, mixed high/low words, and varied signed-looking 64-bit patterns.
- `TEST1(instruction, RD, RS, RT, RSval, RTval)` tests three-register-plus-small-immediate forms such as `dalign` and `dlsa`; it moves two operands into registers, executes `instruction RD, RS, RT, 1`, and prints the destination.
- `TEST2(instruction, RS, RT, RSval, RTval)` tests two-register-plus-immediate forms that update the first register, used for `daui`.
- `TEST3(instruction, RS, RSval)` tests in-place register/immediate forms, used for `dahi` and `dati`.
- `TEST4(instruction, RS, RT, RSval, RTval)` tests two-register forms that overwrite the first register, used for `dbitswap`.
- `TEST5(instruction, RD, RS, RT, RSval, RTval)` tests three-register arithmetic forms such as `ddiv`, `dmod`, `ddivu`, `dmodu`, `dmul`, `dmuh`, `dmulu`, and `dmuhu`.
- `TEST6(instruction, RSval, RD)` tests label-based PC-relative load forms, used for `ldpc` and `lwupc`.

## Control Flow

`main()` contains a single `#if (__mips_isa_rev>=6)` block. When enabled, it prints a heading for each instruction family and then invokes one of the test macros across many register and operand combinations. When disabled, no instruction tests are compiled and the program exits normally.

Each arithmetic macro moves C operand values into named MIPS registers, emits the instruction under test, moves the destination back into a C `unsigned long long`, and prints `instruction:: result`. The tests intentionally rotate through caller-saved and saved register names such as `t*`, `v*`, `a*`, and `s*` to broaden register-decoder coverage.

The PC-relative macro `TEST6` defines a local label, places two no-op-style integer instructions at the label, executes `ldpc` or `lwupc` against that label, copies the result to C, and prints it. This mirrors the label-based strategy in the separate PC instruction test but uses 64-bit output storage.

## Dependencies

The only C include is `<stdio.h>`. The assembly requires a MIPS64 Release 6 assembler and runtime supporting the tested instruction set: `dalign`, `daui`, `dahi`, `dati`, `dbitswap`, doubleword divide/modulo, doubleword multiply/high multiply variants, `dlsa`, `ldpc`, and `lwupc`.

The code depends on GNU C inline assembly, standard MIPS register aliases, and the compiler-provided `__mips_isa_rev` feature macro. It does not depend on any local headers or external helper APIs.

## Integration Points

As a Valgrind none-test, the file integrates through the MIPS64 test build and stdout comparison harness. It stresses Valgrind's R6 decoder and execution semantics for 64-bit integer operations, immediate fields, signed versus unsigned division/modulo, multiply-high behavior, bit-order transforms, and PC-relative loads.

The use of concrete register names makes it useful for detecting translation bugs that depend on guest register number, not only instruction semantics. The label-based `ldpc`/`lwupc` cases also integrate instruction emulation with guest memory reads from the code stream.

## Risks

Division and modulo cases use arbitrary 64-bit bit patterns. The current `mem[]` values avoid obvious zero divisors in tested pairings, but future edits must preserve that or account for architecture-defined divide-by-zero behavior.

The macros do not use `.set push`/`.set noreorder` except in `TEST6`; arithmetic instructions are straight-line and usually safe, but adding branch-sensitive cases would need more assembler-state control. The clobber lists name the concrete GPRs passed to each macro and `memory`; incorrect clobbers could let the compiler reuse a register holding C state.

All outputs are printed as `unsigned long long`, so signed operations such as `ddiv`, `dmod`, `dmul`, and `dmuh` are observed by their raw bit pattern. This is appropriate for regression output but can be misread if expected values are recalculated as decimal signed integers.

## Test and Build Signals

Build success requires an R6-capable MIPS64 toolchain; older ISA builds should compile the empty guarded body. Assembler errors for any mnemonic or operand shape indicate an ISA selection or toolchain capability problem.

Runtime signals are deterministic headings and result lines for every macro invocation, no arithmetic traps, and expected-output agreement under Valgrind. Strong regression signals include mismatches in signed/unsigned division families, multiply-high variants, `dalign` immediate handling, `dbitswap` bit ordering, and PC-relative `ldpc`/`lwupc` loads.

# Research: sources/valgrind/none/tests/nanomips/arithmetic.S

## Purpose

`arithmetic.S` is a generated-style nanoMIPS assembly regression test for arithmetic instructions and immediate-add encodings. It runs many operand/register combinations, prints each result through `mwrap_printf`, and exits with zero.

## Important APIs/Data Structures

- `test_ints` is a 12-word data table containing zero, all ones, alternating bit patterns, small positive/negative values, and mixed hex constants.
- Macro `THREE_REG` loads two memory operands into source registers, executes a three-register arithmetic instruction, and prints result plus both inputs.
- Macro `TWO_REG_16` covers two-register forms where one source is also destination and prints the old destination value.
- Macro `TWO_REG_1_IMM` covers register/immediate forms.
- Macro `ONE_REG_1_IMM` covers one-register immediate forms where the register is both source and destination.
- Macro `TWO_REG_1_IMM_SPECIAL` handles special register/base cases, including stack save/restore of the special register.
- `main` is the only exported function and uses nanoMIPS `save`/`restore.jrc` prologue/epilogue.

## Control Flow

After setting `.set noreorder` and `.set nomacro`, `main` allocates stack space and saves callee-saved registers. It then expands hundreds of macro invocations grouped by comment headers: `add`, `addu[32]`, `addu[16]`, `addu[4x4]`, `div`, `divu`, `mod`, `modu`, `muh`, `muhu`, `mul[32]`, `mul[4x4]`, `mulu`, `sub`, `subu[32]`, `subu[16]`, and several `addiu[...]` forms including `gp`, `sp`, small-register, and negative-immediate encodings.

Each macro creates a format string in `.data`, returns to `.text`, loads operands from `test_ints`, executes one target instruction, moves arguments into `$a0`-style calling registers, obtains `mwrap_printf` with `lapc[48]`, and calls it via `jalrc`. The function finishes by setting `$a0` to zero and returning through `restore.jrc`.

## Dependencies

- Requires a nanoMIPS-capable assembler accepting bracketed instruction forms such as `addu[32]`, `addiu[gp48]`, `save`, `restore`, `lapc[48]`, and `jalrc`.
- Depends on `mwrap_printf.c` being linked as `mwrap_printf`.
- Depends on the nanoMIPS ABI register names used throughout (`$a0`-`$a7`, `$s*`, `$t*`, `$ra`, `$sp`, `$gp`).
- Build integration supplies `-Wa,-mpic` from the local Makefile.

## Integration Points

- Built as the `arithmetic` check program by the nanoMIPS `Makefile.am`.
- Its stdout is compared with `arithmetic.stdout.exp` via `arithmetic.vgtest`.
- Exercises Valgrind's nanoMIPS decoder and execution semantics for arithmetic operations, signed/unsigned division and modulus, high-half multiply, compact instruction encodings, stack-relative encodings, and global-pointer-relative encodings.

## Risks

- The file is large and repetitive; a single macro-format change affects hundreds of expected-output lines.
- Many tests use `$ra` as a temporary before calls, so macro sequencing must reload the call target after operand setup.
- The generated labels (`message1` etc.) must remain unique.
- Because this is pure assembly, assembler version differences in nanoMIPS mnemonic spelling or pseudo-op expansion can break the build.

## Test/Build Signals

- Build signal: the assembler accepts all nanoMIPS arithmetic mnemonics and the program links with `mwrap_printf`.
- Runtime signal: stdout contains deterministic lines for every grouped arithmetic instruction family.
- Correctness signal: `arithmetic.vgtest` stdout diff against `arithmetic.stdout.exp`.

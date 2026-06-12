# Research: sources/valgrind/none/tests/nanomips/bits.S

## Purpose

`bits.S` is a nanoMIPS assembly regression test for bit-counting, logical, shift/rotate, immediate logical, extract, insert, and extract-word instructions. It executes many fixed operand/register combinations and prints each result through `mwrap_printf`.

## Important APIs/Data Structures

- `test_words` is an eight-word table with zero, all ones, alternating bit patterns, and mixed constants.
- `test_shifts` is an eight-word table with shift counts around byte and word boundaries: 0, 1, 7, 8, 16, 17, 31, and 32.
- Macros `TWO_REG`, `THREE_REG`, `TWO_REG_16`, `TWO_REG_1_IMM`, `TWO_REG_2_IMM`, `TWO_REG_2_IMM_B`, and `THREE_REG_1_IMM` load operands, execute one target instruction, and print result/input fields.
- `main` is the exported entry point with a compact nanoMIPS save/return sequence.

## Control Flow

`main()` saves `$ra`, disables reordering/macros, and expands grouped macro invocations for `clo`, `clz`, `not`, `seb`, `seh`, `and[32]`, `nor`, `or[32]`, `xor[32]`, compact logical forms, variable rotates/shifts, immediate logical forms, immediate rotates/shifts, `ext`, `ins`, and `extw`.

For every invocation, the macro emits a private format string, loads operands from `test_words` or `test_shifts`, runs the instruction, moves printf arguments into ABI registers, resolves `mwrap_printf` via `lapc[48]`, and calls it with `jalrc`. The program returns zero after restoring `$ra`.

## Dependencies

- Requires a nanoMIPS assembler supporting the tested mnemonics and compact/bracketed forms.
- Depends on `mwrap_printf.c` at link time.
- Uses nanoMIPS register names and call/return instructions such as `save`, `jrc`, `lapc[48]`, and `jalrc`.
- Build integration supplies assembly flags from `Makefile.am`, including `-Wa,-mpic`.

## Integration Points

- Built as the `bits` check program by `none/tests/nanomips/Makefile.am`.
- Paired with `bits.vgtest` and `bits.stdout.exp`.
- Exercises Valgrind's nanoMIPS bit manipulation decoder paths, immediate-field extraction, shift-count behavior, and signed extension semantics.

## Risks

- Expected output is tightly coupled to macro print formats and invocation order.
- Shift count 32 and extract/insert boundary cases are architecture-sensitive and may expose assembler or simulator interpretation differences.
- The file uses many generated labels; uniqueness is required for assembly.
- Macro-generated `.data` interleaving with `.text` requires assembler support for repeated section switching.

## Test/Build Signals

- Build signal: successful assembly and link of the `bits` target with `mwrap_printf`.
- Runtime signal: deterministic stdout sections corresponding to each comment-labeled instruction family.
- Correctness signal: stdout diff against `bits.stdout.exp` under the nanoMIPS Valgrind test harness.

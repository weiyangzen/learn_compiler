# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/pass32/Makefile.inc

## Purpose
This make fragment registers 32-bit DWARF2 pass-through and directive-validation tests.

## Important APIs/data structures
It appends `modules/dbgfmts/dwarf2/tests/pass32/dwarf2_pass32_test.sh` to `TESTS`. It distributes the script, `dwarf32-err.asm`, its expected `.errwarn` file, `dwarf32_testhd.asm`, and its expected `.hex` fixture.

## Control flow
When included, it contributes one shell test wrapper and the data files needed by the shared `out_test.sh` harness.

## Dependencies
The fragment depends on the pass32 shell script and fixture files. It also depends on the assembler supporting `-f elf -p gas -g dwarf2`, as used by the script.

## Integration points
The test group links GAS parser behavior, `.file` and `.loc` directive parsing, pass-through of explicit debug sections, and 32-bit ELF DWARF2 output validation.

## Risks
The group mixes expected errors/warnings and successful object-output comparisons, so harness naming or fixture drift can mask whether a failure is parser validation or binary-output related.

## Test/build signals
`make check` should discover `dwarf2_pass32_test.sh`; passing status means both expected diagnostics and expected object hex for pass32 inputs match.

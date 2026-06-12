# Research: sources/valgrind/none/tests/nanomips/pc_instructions.S

## Purpose

`pc_instructions.S` verifies nanoMIPS program-counter-relative arithmetic, load, and store instructions under Valgrind. It checks that PC-relative values and PC-addressed memory accesses produce deterministic results.

## Important APIs and Data Structures

- `test_data` is a 16-word table initialized to values `0x0` through `0xf`.
- `print_4_hex_num` is the four-word dump format used after PC-relative stores.
- Macros `ADDIU_PC`, `ALUI_PC`, `LOAD_PC`, and `STORE_PC` encapsulate the test cases.
- `cleanup_test_data` restores `test_data` after store tests.
- `print_test_data` prints the full 16-word table in four lines.

## Control Flow

`main` saves `$ra`, then runs `addiupc[32]`, `addiupc[48]`, `aluipc`, `lwpc`, and `swpc` sections. The arithmetic macros execute the PC-relative instruction at a local label and subtract the label-derived base so stdout reports the effective immediate contribution. `LOAD_PC` reads values from `test_data`. `STORE_PC` writes a value with `swpc`, prints the table, then calls cleanup before the next case.

## Dependencies

The file depends on assembler support for nanoMIPS PC-relative mnemonics and relocations including `%pcrel_hi`, `%hi`, `lwpc`, `swpc`, `balc`, and `jrc`. It depends on `mwrap_printf` for output and on the test harness for stdout comparison.

## Integration Points

The test integrates with the nanoMIPS `none` tests and the expected output file `pc_instructions.stdout.exp`. It targets Valgrind/VEX decoding and lifting of PC-relative address formation, relocation handling, load/store address calculation, and branch-to-helper call sequences.

## Risks

PC-relative expected values are sensitive to label placement, alignment, instruction width, and relocation semantics. Adding code before labels or changing `.align` can change correct output. Store tests mutate shared `test_data`, so cleanup correctness is required to isolate cases.

## Test and Build Signals

Success is stdout matching `sources/valgrind/none/tests/nanomips/pc_instructions.stdout.exp`, which begins with `addiupc[32]` and `addiupc[48]` immediate checks. Build failures indicate missing assembler relocation or instruction support. Runtime mismatches point to PC base, sign extension, relocation high-part, or PC-relative memory translation errors.

# Research: sources/valgrind/none/tests/s390x/srnmt.c

## Purpose
Exercises the s390x `srnmt` instruction, which sets the decimal floating-point rounding mode from a base/displacement form. It confirms that different base/displacement combinations produce expected FPC rounding-mode fields.

## Important APIs/Data Structures
Macros `srnmt(b,d)` and `srnmt0(d)` emit the instruction using opcode helper macros from `opcodes.h`; `get_dfp_rounding_mode()` uses `stfpc` and extracts bits 4..6. `main()` prints the initial and updated rounding mode values.

## Control Flow
The program reads the initial FPC rounding mode, executes a fixed sequence of `srnmt` operations with bases including register 8 and register 0, then prints the mode after each operation.

## Dependencies
Uses `<assert.h>`, `<stdlib.h>`, `<stdio.h>`, and the scoped source-visible dependency `opcodes.h` for the `SRNMT` encoding macro. It depends on s390x FPC instructions and inline assembly.

## Integration Points
Integrates with the s390x opcode tests to validate instruction encoding and Valgrind's tracking of decimal floating-point control state.

## Risks
Requires hardware or an emulator supporting decimal floating-point mode control. Since expected values are printed rather than asserted in C, the harness must compare stdout against expected output.

## Test/Build Signals
Build success requires `SRNMT` macro availability and assembler compatibility. Runtime signal is the sequence of `rounding mode =` lines; mismatches indicate FPC update or base/displacement decoding errors.

# Research: sources/valgrind/none/tests/ppc32/power5+_round.c

## Purpose

`power5+_round.c` tests Power5+ floating-point rounding instructions: `frin`, `friz`, `frip`, and `frim`. It compares returned double values against expected bit patterns for infinities, signed zero, finite positive/negative values, tiny magnitudes, and NaN.

## Important APIs and Data Structures

- FPRF constants define expected FPSCR classification masks, though active comparisons currently do not enforce them.
- The `fpscr` union overlays a `double` with bitfields exposing a 17-bit `fprf` value.
- `DO_TEST(op,in,out,rf)` runs a rounding instruction over an input array, captures FPSCR with `mffs`, compares the returned double to the expected output via `bcmp`, and prints `PASS` or `FAIL`.
- Arrays such as `set`, `frin`, `friz`, `frip`, and `frim` encode the main expected results. The `set2` variants cover fractional and very small magnitudes.

## Control Flow

`main` creates `inf`, negative zero, and `nan` via `strtod`. Two disabled `if (0)` blocks contain comparison/FPRF and `frsp` tests that are intentionally not active until FPRF support is implemented. The active block runs `DO_TEST` for each of `frin`, `friz`, `frip`, and `frim` across the main and secondary input sets, printing input, result, captured `fpscr.fprf`, and pass/fail status.

## Dependencies

- `<stdio.h>`, `<stdlib.h>`, and `<strings.h>` for `bcmp`.
- GCC inline assembly with floating-point operands.
- PPC assembler support for Power5+ rounding instructions and `mffs`.
- IEEE double behavior for infinities, NaN, and signed zero.

## Integration Points

The test integrates as a standalone PPC floating-point semantic test in Valgrind. It is particularly useful for checking instruction behavior independently of C library rounding functions because each operation is executed directly through inline assembly.

## Risks

- `fpscr` bitfield layout is compiler- and endianness-sensitive; the active PASS/FAIL check avoids relying on it, but printed FPRF values still depend on that layout.
- FPRF validation is disabled, so a run can pass value checks while FPSCR classification is wrong.
- `bcmp` checks exact double representation, which is correct for this test but makes NaN payload or signed-zero differences visible.
- The filename includes `+`, which can require quoting in shell commands.

## Test and Build Signals

Successful execution prints rows beginning with `frin`, `friz`, `frip`, and `frim`, each ending in `PASS`. Any `FAIL` indicates an exact result bit mismatch for the tested rounding instruction.

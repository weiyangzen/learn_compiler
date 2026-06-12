# Research: sources/valgrind/none/tests/ppc64/test_mod_instructions.c

## Purpose
Tests ISA 3.0 modulo instructions for signed and unsigned 32-bit and 64-bit operands: `modsw`, `moduw`, `modsd`, and `modud`. The test stresses edge ranges near minimum negative values, maximum positive/unsigned values, and values around zero.

## Important APIs/Data Structures
- `test_modsd`, `test_modud`, `test_modsw`, and `test_moduw` are inline-assembly wrappers returning the instruction result.
- Range macros define signed int, signed long, unsigned int, and unsigned long test regions, including `SI_NEGATIVE_START`, `DI_NEGATIVE_START`, `UI_START`, and `UL_START`.
- `main` owns all source/destination variables and nested loop structure for each operand width/sign.

## Control Flow
Under `HAS_ISA_3_00`, `main` runs separate nested loops for signed 32-bit negative/zero/positive regions, signed 64-bit negative/zero/positive regions, unsigned 32-bit high and near-zero regions, and unsigned 64-bit high and near-zero regions. Each iteration calls the matching wrapper and prints the result. If `debug` is defined at compile time, it prints inputs as well; otherwise it prints compact result-only lines. Without ISA 3.0 support, it prints `HAS_ISA_3_00 not detected.`

## Dependencies
- Gated by `HAS_ISA_3_00`.
- Requires PPC64 assembler support for `modsd`, `modud`, `modsw`, and `moduw`.
- Uses only standard I/O outside inline assembly.
- Depends on C integer widths matching PPC64 expectations for `int`, `long`, `unsigned`, and `unsigned long`.

## Integration Points
- Standalone Valgrind PPC64 regression with basename-matched `.vgtest`, `.stdout.exp`, and `.stderr.exp`.
- Complements the vector modulo coverage in the ISA 3.1 VRT harness by testing scalar GPR modulo instructions.
- Expected output is deterministic result text rather than explicit pass/fail assertions.

## Risks
- Some near-zero loops include divisor zero. The ISA instruction semantics and Valgrind emulation must agree on modulo-by-zero behavior; replacing the inline instruction with C `%` would not be equivalent.
- Signed edge values rely on two's-complement PPC64 behavior and exact C type sizes.
- The non-debug output omits operands, making failures harder to localize without rebuilding with `debug`.

## Test/Build Signals
- Supported runs print many `mod* result = ...` lines.
- Unsupported builds print `HAS_ISA_3_00 not detected.`.
- The sibling expected-output files determine regression success.

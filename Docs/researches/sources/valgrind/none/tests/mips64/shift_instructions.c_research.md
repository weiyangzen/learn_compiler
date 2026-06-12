# Research: sources/valgrind/none/tests/mips64/shift_instructions.c

## Purpose

`shift_instructions.c` is a MIPS64 integer instruction regression test for shifts and rotates. It drives a broad matrix of immediate and variable shift forms across predefined register values and prints each macro-generated result for expected-output comparison.

## Important APIs/Data Structures

- `logical_op` enumerates the tested instruction groups: 64-bit rotates and shifts, 32-bit rotates and shifts, and arithmetic/logical left/right forms.
- `init_reg_val2()`, `reg_val1`, `reg_val2`, `N`, `TEST1`, and `TEST2` are supplied by included integer-test support.
- `TEST2(...)` is used for immediate shift forms, passing instruction text, source value, immediate amount, destination register name, and source register name.
- `TEST1(...)` is used for variable shift forms, passing instruction text, source value, shift-register value, destination, source, and shift-register names.

## Control Flow

`main()` initializes the second register-value array, then loops through every `logical_op` and every index `0..N-1`. A large `switch` expands the appropriate `TEST1` or `TEST2` invocations for each operation.

Release-2-only instructions (`drotr`, `drotr32`, `drotrv`, `rotr`, `rotrv`) are wrapped in `#if (__mips == 64) && (__mips_isa_rev >= 2)`. Other MIPS64 shift instructions run unconditionally in the test body. Immediate cases use shift amounts including `0x00`, `0x03`, `0x0f`, and `0x1f`; variable cases pair `reg_val1[i]` or `reg_val2[i]` with reverse-indexed shift values.

## Dependencies

- Standard C dependency: `<stdio.h>`.
- Local integer-test dependencies: `const.h` and `macro_int.h`.
- Requires MIPS assembler support for the named shift/rotate instructions and register aliases used in macro text.
- Requires the included macros to print stable stdout and to bind C values into the requested MIPS registers.

## Integration Points

- Integrates with `shift_instructions.vgtest` and ISA-specific expected stdout files.
- Stresses Valgrind's MIPS64 instruction decoder for immediate shift encodings, variable shift encodings, release-2 rotate encodings, and result sign/zero extension behavior.
- The test uses several destination/source register classes (`$t*`, `$a*`, `$s*`) to catch register allocation or guest-state mapping mistakes.

## Risks

- Loop bounds rely on `logical_op` enum ordering and contiguous values.
- Included macros and arrays are a hard contract; renaming local macro parameters or changing register aliases in the instruction strings would alter coverage and output.
- Release-2 guarded cases disappear on older ISA builds, so expected-output selection must match the compiler target.
- The test is stdout-only and will not detect a wrong result unless the expected-output comparison is actually run.

## Test/Build Signals

- Build signal: successful compilation requires the local integer macro headers and a MIPS64-capable assembler.
- Runtime signal: stdout includes repeated lines for `drotr*`, `dsll*`, `dsra*`, `dsrl*`, `rotr*`, `sll*`, `sra*`, and `srl*` forms, with release-2 groups present only on matching targets.
- Validation signal: Valgrind none-test stdout diff against `shift_instructions.stdout.exp-*`.

# Research: sources/valgrind/none/tests/ppc32/round.c

## Purpose

This file is a standalone PowerPC floating-point rounding conformance test from Valgrind's `none/tests/ppc32` suite. It exercises PPC FPSCR rounding-mode control and verifies that conversions and scalar floating-point arithmetic instructions round to the exact expected IEEE-754 bit patterns.

The test covers:

- `double` to `float` conversion at denormal and normalized single-precision boundaries.
- `int` to `float` conversion, and `long` to `double` conversion when compiled for `__powerpc64__`.
- Single-precision arithmetic instructions: `fadds`, `fsubs`, `fmuls`, `fdivs`, `fmadds`, `fmsubs`, `fnmadds`, and `fnmsubs`.
- Double-precision arithmetic instructions: `fadd`, `fsub`, `fmul`, `fdiv`, `fmadd`, `fmsub`, `fnmadd`, `fnmsub`, and `fsqrt`.

## Important APIs and Data Structures

- `bool_t` is a local boolean enum with `FALSE` and `TRUE`.
- `flt_op_t` enumerates the PPC floating-point operations under test. Its order is used directly by loops in `test_float_arithmetic_ops()`, so enum ordering is behaviorally significant.
- `round_mode_t` enumerates FPSCR rounding modes: nearest, zero, plus infinity, and minus infinity. `round_mode_name[]` maps them to stable output labels.
- `flt_overlay` overlays a `float` with sign, exponent, and fraction bitfields. It has a `VGP_ppc64le_linux` conditional layout for little-endian PPC64.
- `dbl_overlay` overlays a `double` with sign, exponent, high fraction, low fraction, and a `hi`/`lo` pair view. It also has a little-endian PPC64 layout branch.
- `denorm_small`, `dbl_denorm_small`, and `norm_small` are initialized by constructing exact bit layouts rather than relying on library constants.
- `debug` gates verbose bit-pattern printing, but defaults to `FALSE`.
- `long_is_64_bits` is computed from `sizeof(long)` and controls whether `check_int_to_flt_round()` also tests long-to-float conversion.

The test's public surface is just `main()`. All other routines are file-local in practice, though not declared `static`.

## Control Flow

`main()` calls `init()` to construct the smallest single denormal, smallest double denormal, and smallest normalized single. It then accumulates nonzero status bits from each test family and returns the aggregate status.

The conversion tests follow this pattern:

- `test_dbl_to_float_convert()` builds two non-representable `double` values around two adjacent `float` values. It checks all four rounding modes via `check_dbl_to_flt_round()`.
- `test_int_to_float_convert()` chooses positive and negative integers just outside exact single-precision representation and checks all rounding modes via `check_int_to_flt_round()`.
- `test_long_to_double_convert()` is enabled only for `__powerpc64__` and repeats the same idea around double-precision representability boundaries.

Arithmetic tests are split by whether they model guard bits:

- `check_single_arithmetic_op()` tests simple single-precision add, subtract, multiply, and divide cases near the smallest single denormal, comparing the rounded single operation result against a double overlay expectation.
- `check_single_guarded_arithmetic_op()` constructs cases with explicit guard-bit patterns for single-precision arithmetic and fused multiply-add/subtract variants. It computes `lo`, `hi`, guard bits, and tie-to-even expectations for each mode, sign, and guard nibble.
- `check_double_guarded_arithmetic_op()` performs the analogous double-precision checks, with lookup tables for divide and square-root cases that produce controlled guard-bit patterns.
- `test_float_arithmetic_ops()` runs the operation loops in three groups: float operators without guard bits, float operators with guard bits, and double operators with guard bits.

Each checker sets the hardware rounding mode before executing the conversion or inline assembly instruction, compares raw sign/exponent/fraction fields, prints `PASSED` or `FAILED`, and ORs failures into the returned status.

## Dependencies

The only C library headers are `stdio.h`, `stdlib.h`, and `limits.h`. The file does not call libm.

The real dependencies are architecture and compiler behavior:

- PowerPC inline assembly is required. `set_rounding_mode()` uses `mtfsfi 7, imm` to set the FPSCR rounding-mode field.
- Arithmetic execution uses PPC floating-point instruction mnemonics embedded in GCC-style inline assembly.
- The code relies on compiler support for `%a` hexadecimal floating-point `printf` formatting.
- Exact bitfield layout is compiler- and ABI-sensitive. The source compensates for `VGP_ppc64le_linux`, but the ppc32 path assumes the non-little-endian layout branch.
- The `__powerpc64__` branch adds a long-to-double test when the same source is compiled for a 64-bit PowerPC target.

## Integration Points

This file integrates with the Valgrind test suite as a program named `round`. The companion test descriptor is `sources/valgrind/none/tests/ppc32/round.vgtest`, which contains `prog: round`. Expected output files exist next to the source as `round.stdout.exp` and `round.stderr.exp`.

Within Valgrind testing, the program is useful because it drives PPC instructions under controlled rounding modes and emits deterministic `near`, `zero`, `+inf`, and `-inf` result lines. Valgrind's PPC frontend, VEX IR translation, and floating-point helper paths must preserve FPSCR rounding semantics closely enough for these bitwise comparisons to pass.

The file is also listed as a ppc32 check program in the local Automake metadata, so a normal suite build produces an executable named `round` for the ppc32 tests.

## Risks

- The test is highly sensitive to host/compiler floating-point behavior. Optimizations that fold conversions or arithmetic outside the intended FPSCR mode could invalidate the checks.
- Bitfield overlays of IEEE-754 values are nonportable C. They are deliberate here, but endian, ABI, and compiler layout differences can break expected comparisons.
- The inline assembly constraints force floating-point registers but depend on the compiler preserving the intended operation ordering around `mtfsfi`.
- `check_int_to_flt_round()` prints the original value with `%d` even when the second iteration converts `long`; this is acceptable for the chosen ppc32-size values but would be risky if widened test values were added.
- Some expected cases are hand-encoded lookup tables for divide and square root guard patterns. Maintenance errors in those tables would look like architecture or Valgrind rounding failures.
- `main()` calls `test_int_to_float_convert("test (float)int convert")` twice. That duplicates output and runtime; it may be intentional historical coverage, but it is a suspicious redundancy.

## Test and Build Signals

Build signals:

- The source must be compiled for a PowerPC target with GCC-compatible inline assembly.
- It is expected to build into the `round` test executable in the ppc32 `none/tests` suite.
- The source itself has no external library dependency beyond libc.

Runtime signals:

- Passing checks print lines containing `PASSED` for each rounding mode and operation.
- A failed comparison prints the expected and actual floating-point bit-layout details and returns a nonzero process exit code.
- `round.vgtest` invokes the executable as `round`; expected stdout/stderr fixtures sit next to the source.

No local build or test execution was run for this research note because the current environment is not a ppc32 Valgrind test target.

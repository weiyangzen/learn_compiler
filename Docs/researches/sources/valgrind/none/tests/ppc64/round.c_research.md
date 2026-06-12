# Research: sources/valgrind/none/tests/ppc64/round.c

## Purpose
`round.c` is a ppc/ppc64 floating-point rounding regression test. It verifies that binary floating-point conversions and arithmetic honor the current FPSCR rounding mode for denormal boundaries, guard-bit cases, single-precision operations, double-precision operations, fused operations, square root, and integer-to-floating conversions.

## Important APIs/data structures
The main enums are `flt_op_t` for instruction families and `round_mode_t` for FPSCR modes. `flt_overlay` and `dbl_overlay` expose float/double sign, exponent, and fraction fields with endian-specific bitfield layouts. Global values `denorm_small`, `dbl_denorm_small`, and `norm_small` are initialized to boundary operands used by many checks.

Key helpers are `set_rounding_mode`, `check_dbl_to_flt_round`, `test_dbl_to_float_convert`, `check_int_to_flt_round`, `check_long_to_dbl_round`, `check_single_arithmetic_op`, `check_single_guarded_arithmetic_op`, and `check_double_guarded_arithmetic_op`. Inline assembly macros inside the check functions emit the actual PowerPC operations (`fadds`, `fsubs`, `fmuls`, `fdivs`, fused single operations, double operations, and `fsqrt`).

## Control flow
Initialization constructs the smallest single denormal, smallest double denormal, and smallest normalized single by writing overlay fields directly. Conversion tests construct values between adjacent representable numbers, set each rounding mode, perform C casts, and compare raw bit fields against expected rounded values.

Arithmetic tests iterate over rounding modes, signs, and guard-bit patterns. They synthesize operands that force specific low-order guard states, execute the target instruction through inline assembly, compute the expected adjacent `lo`/`hi` result according to the rounding mode, and compare raw result fields. The final test driver runs conversion and arithmetic groups, accumulating failures through integer status bits and printing `PASSED` or `FAILED` lines expected by `round.stdout.exp`/`round.stderr.exp`.

## Dependencies
The source depends on ppc floating-point inline assembly and FPSCR control via `mtfsfi`. It includes only standard headers but assumes GNU C extensions such as `__PRETTY_FUNCTION__`, statement-style assertions, inline assembly, and endian macros like `VGP_ppc64le_linux`. Long-to-double coverage is guarded by `__powerpc64__`.

## Integration points
The companion `round.vgtest` drives this executable in the Valgrind testsuite, and `round.stdout.exp`/`round.stderr.exp` define expected output. The test exercises Valgrind/VEX translation of FPSCR rounding state and emitted ppc floating-point instructions rather than libc math behavior.

## Risks
The bitfield overlays are compiler- and endian-sensitive. The test intentionally compares exact bit layouts, so harmless-looking formatting or rounding-mode changes can churn expected output. Some printed operands are normalized to avoid low-bit formatting noise; removing that can create unstable diffs across compilers. Since the test mutates FPSCR globally, early exits or added code can leak rounding state into later checks.

## Test/build signals
Successful build on ppc/ppc64 with GNU inline assembly is the first signal. Runtime success is shown by all emitted cases printing `PASSED` and by matching `round.stdout.exp`; failures print expected and rounded bit-level values. On non-ppc hosts this source is not a meaningful standalone test because the assembly and FPSCR operations are target-specific.

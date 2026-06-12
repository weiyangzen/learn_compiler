# Research: sources/valgrind/none/tests/ppc64/test_isa_2_06_part3.c

## Purpose

This file is the third PowerPC/VSX ISA 2.06 regression test slice. Under `HAS_VSX`, it focuses on reciprocal and reciprocal-square-root estimates, square-root and test instructions, scalar/vector floating-point conversions, rounding and sign-manipulation operations, integer-to-floating conversions, signed and unsigned division-extension variants, `ftsqrt`, and `popcntw`.

## Important APIs/Data Structures

- `check_estimate()` is the distinctive helper in this file. It validates approximate reciprocal and reciprocal-square-root instructions by tolerance or masked high bits rather than exact bit-for-bit matching.
- `precision_type_t` distinguishes single and double precision test handling.
- `vx_fp_test_type` distinguishes scalar word conversion, single/double conversion, estimate operations, and default raw-result operations.
- `vx_fp_test_t` describes one-argument VSX FP operations and test-div/test-sqrt operations.
- `vx_intToFp_test_t` describes vector integer-to-floating conversion cases backed by `doubleWord[]` and `singleWord[]`.
- `div_ext_test_t` describes `divdeu`/`divwe` variants by width and OE form.
- `spec_fargs` and `spec_sp_fargs` are populated by `build_special_fargs_table()` with finite, zero, infinity, NaN, denormal, and extra conversion values.
- `all_tests[]` groups category callbacks behind `SCALAR_DIV_INST` and `OTHER_INST` command-line masks.

## Control Flow

`main()` parses `-d`, `-o`, `-A`, and `-h`, then dispatches selected `all_tests[]` categories. Like part2, a zero initial mask means categories run only when selected by an option.

`test_vsx_one_fp_arg()` drives the largest instruction set. It determines scalar versus vector form, precision, sparse single-to-double packing, and estimate handling, then loads the correct lanes, executes the wrapper, and prints either raw hex results or PASS/FAIL estimate checks. `test_int_to_fp_convert()` does similar lane packing for integer conversion sources.

`test_vx_tdivORtsqrt()` covers CR-producing `xstsqrtdp`, `xvtsqrtdp`, `xvtsqrtsp`, `xvtdivdp`, and `xvtdivsp`, resetting FPSCR/CR/XER close to the instruction execution and printing CR1-derived flags. `test_div_extensions()` repeats division tests for normal and dot forms, with OE controlled through `do_OE`. `test_ftsqrt()` and `test_popcntw()` are direct focused instruction loops.

## Dependencies

The file depends on standard C, `<math.h>` for classification/tolerance checks, `<unistd.h>` for `getopt`, `<altivec.h>`, PPC/VSX inline assembly, and feature macros such as `HAS_VSX`, `VGP_ppc64le_linux`, and `__powerpc64__`. No project-local headers are included.

## Integration Points

The file integrates with the Valgrind PPC64 test suite through its executable stdout and command-line group selection. Estimate instructions are intentionally integrated through semantic PASS/FAIL tolerance output rather than exact expected bits because implementations may return different legal estimates. ISA-width integration is handled with `__powerpc64__` around doubleword division-extension cases; endian integration is handled manually for scalar VSX lanes and sparse single-to-double layouts.

## Risks

- Approximate estimate validation is necessarily tolerant; it may hide low-bit discrepancies that are acceptable by ISA rules but still complicate debugging.
- Sparse vector packing for single-to-double conversions is endian-sensitive and easy to regress.
- As in part2, no command-line option means no test category is selected.
- Floating-point classification and NaN handling can vary subtly across compiler/runtime settings.
- The file depends on exact inline-assembly mnemonics and register constraints, so compiler or assembler drift can break build coverage.

## Test/Build Signals

Build signals are successful PPC/VSX compilation with `HAS_VSX`. Runtime signals include output from `-A`, PASS results for estimate checks, stable CR output for test-div/test-sqrt and `ftsqrt`, no unexpected exits from invalid division mode selection, and correct freeing of special argument tables at exit.

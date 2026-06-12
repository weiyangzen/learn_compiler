# Research: sources/newlib-cygwin/newlib/libm/test/erff_vec.c

## Purpose

`erff_vec.c` contains single-precision error-function fixtures for the newlib libm tests. It validates `erff` across negative inputs, ordinary transition values, and large positive inputs where float results should be one.

## Important APIs/Data Structures

- `one_line_type erff_vec[]` is the fixture table, storing row metadata, `__LINE__`, expected result words, and input words.
- The table mirrors the broad input regions used by `erf_vec.c`, but with float-precision expected outputs.
- `test_erff(m)` calls `run_vector_1(m, erff_vec, (char *)(erff), "erff", "ff")`.
- The `"ff"` signature tells the runner to use the float-return/float-argument calling convention.

## Control Flow

Execution enters through `test_erff`; the shared runner performs the actual loop. For each row before the sentinel, it reconstructs the float input, calls `erff`, compares the result with the encoded expected value, and uses the embedded line number for diagnostics.

## Dependencies

The file depends on `test.h` and a linked `erff` implementation. It relies on the vector runner's ability to interpret float fixture rows and on compiler support for the legacy wrapper definition style.

## Integration Points

`test_erff` is the suite-visible hook. The table integrates with `erfcf_vec.c` for complementary float error-function coverage and with `erf_vec.c` for precision-family comparison.

## Risks

The table includes saturation-to-one cases that depend on float precision and libm range handling. Negative rows require correct sign propagation. Encoded word fixtures are easy to break through mechanical editing, and signature mistakes can invalidate every row.

## Test/Build Signals

Build signals include clean compilation against the harness and successful link resolution for `erff`. Runtime signals include passing negative-region, transition-region, and large-positive saturation cases, plus correct sentinel termination.

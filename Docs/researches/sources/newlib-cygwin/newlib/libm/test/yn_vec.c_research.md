# Research: sources/newlib-cygwin/newlib/libm/test/yn_vec.c

## Purpose
This file defines double-precision vector tests for `yn`, the integer-order Bessel function of the second kind. It exercises multiple orders and positive floating-point inputs.

## Important APIs/Data Structures
The important table is `one_line_type yn_vec[]`. Each row carries expected output words plus two inputs: an integer order and a double argument. The hook `test_yn(m)` calls `run_vector_1(m, yn_vec, (char *)(yn), "yn", "did")`.

## Control Flow
The harness calls `test_yn`, and `run_vector_1` dispatches every row to `yn` until the `0,` sentinel. The signature string indicates a double result from an integer and a double argument.

## Dependencies
It includes `test.h`, the shared vector runner, and the libm `yn` function. The file assumes the harness can reconstruct the integer argument and double input from the encoded row fields.

## Integration Points
This source is integrated into the newlib libm accuracy tests. It complements `y1_vec.c` by covering variable Bessel order rather than the fixed order-one function.

## Risks
`yn` is numerically sensitive for small inputs and higher orders, so acceptable tolerances are part of the contract. Mislabeling the `"did"` signature or altering row field order would cause invalid calls rather than meaningful test results.

## Test/Build Signals
Passing output confirms that `yn` matches the expected vector tolerances. Build failures usually point to missing `yn` declarations or incompatibility with the vector test harness.

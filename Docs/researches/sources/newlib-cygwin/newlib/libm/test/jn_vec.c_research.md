# Research: sources/newlib-cygwin/newlib/libm/test/jn_vec.c

## Purpose

`jn_vec.c` is a Newlib libm vector-test source for the order-parameter Bessel function `jn`. Unlike `j0` or `j1`, `jn` takes an integer order and a floating-point argument. This file provides encoded expected results for combinations of order values and double arguments, then exposes `test_jn(m)` for the shared vector harness.

The table begins with special simple cases around zero input and then follows a grid-like structure: order values encoded in the middle argument position and repeated double argument values in the final position.

## Important APIs/Data Structures

- `#include "test.h"` is the only include.
- `one_line_type jn_vec[]` is the vector table.
- Rows contain metadata, `__LINE__`, expected double result words, an encoded integer order slot, and encoded double argument words.
- The early rows demonstrate orders corresponding to values such as `0`, `1`, `2`, `3`, and `4`, followed by argument values such as `0.0`, `0.05`, `0.1`, and onward.
- The visible metadata is consistently `61,0,123` for populated rows in this file.
- The table terminates with `0,};`.
- `test_jn(m)` calls `run_vector_1(m,jn_vec,(char *)(jn),"jn","did");`.

## Control Flow

There is no direct loop in the source. `test_jn(m)` delegates execution to `run_vector_1`. The `"did"` descriptor tells the harness to treat the call as a double return, integer first argument, and double second argument.

For each row, the harness decodes the expected result, decodes the integer order and double input, calls `jn(order, x)`, compares the result, and uses the `__LINE__` field for diagnostics. Iteration stops at the sentinel.

## Dependencies

- `test.h`, visible from the include.
- `run_vector_1`, visible from the wrapper call.
- The `jn` math symbol.
- The `one_line_type` encoding that can carry mixed integer and floating-point arguments.

The source has no direct implementation dependency on the Bessel algorithm; it only references the public symbol under test.

## Integration Points

- `jn_vec` is consumed by the common vector harness.
- `test_jn(m)` is the file's callable entry point.
- `"jn"` is the harness label.
- `"did"` is the critical integration contract for decoding mixed argument types.

## Risks

- The integer order is encoded in the same row stream as floating-point words; any descriptor mismatch would scramble argument decoding.
- The table depends on the harness interpreting order and double word fields in exactly the generator's layout.
- Dense repeated rows make copy/paste or generator errors hard to notice visually.
- The sentinel controls the end of the table and must remain intact.
- The legacy wrapper syntax and `(char *)` cast may be problematic under strict compiler settings even though they match the local test pattern.

## Test/Build Signals

- The file has 204 lines.
- `jn_vec` starts at line 2 and the sentinel is on line 203.
- There are 200 brace-started vector rows before the sentinel.
- The direct runtime signal is `test_jn(m)` on line 204 calling `run_vector_1` with `"jn"` and `"did"`.

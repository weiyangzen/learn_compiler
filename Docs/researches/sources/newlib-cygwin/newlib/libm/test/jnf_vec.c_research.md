# Research: sources/newlib-cygwin/newlib/libm/test/jnf_vec.c

## Purpose

`jnf_vec.c` is the single-precision vector-test source for the order-parameter Bessel function `jnf`. It stores expected outputs for combinations of integer order and float argument, then provides the `test_jnf(m)` wrapper that lets the shared vector harness execute those cases.

The row pattern closely parallels `jn_vec.c`, with initial simple cases followed by a grid over small positive arguments and order values. The main distinction visible in this source is the harness signature and metadata used for the float-targeted function.

## Important APIs/Data Structures

- `#include "test.h"` is the only visible include.
- `one_line_type jnf_vec[]` stores the encoded cases for `jnf`.
- Each row contains metadata, `__LINE__`, expected result words, an integer order field, and argument words.
- Populated rows use `32,0,123` as visible metadata.
- The sentinel is `0,};`.
- `test_jnf(m)` calls `run_vector_1(m,jnf_vec,(char *)(jnf),"jnf","fif");`.

## Control Flow

At runtime, the test driver invokes `test_jnf(m)`. That wrapper passes the vector table and `jnf` function pointer to `run_vector_1`.

The `"fif"` descriptor is the key control contract: the harness should decode a float return value, an integer order argument, and a float input argument. It then calls `jnf(order, x)` for each row until the sentinel and compares against the encoded expected value.

## Dependencies

- `test.h`, visible from the include.
- `run_vector_1`, visible from the wrapper call.
- The `jnf` math symbol.
- The shared `one_line_type` vector row format.

There are no additional visible source dependencies in this file.

## Integration Points

- `jnf_vec` is the table integrated with the harness.
- `test_jnf(m)` is the callable wrapper.
- `"jnf"` is the harness-visible name.
- `"fif"` binds this table to the float-return, integer-plus-float argument shape.

## Risks

- The order argument and float argument share a compact encoded row format; a wrong signature string would produce invalid calls or false failures.
- The table looks very similar to the double `jn` table, so edits can accidentally mix float and double expectations.
- Rounded comments are absent in much of this file, leaving the hex payload as the only practical source of truth.
- A corrupted sentinel can cause out-of-bounds table iteration.
- The old-style wrapper and function-pointer cast are legacy harness idioms and may be compiler-sensitive.

## Test/Build Signals

- The file has 204 lines.
- `jnf_vec` starts at line 2 and terminates at line 203.
- There are 200 brace-started vector rows before the sentinel.
- The direct test signal is `test_jnf(m)` on line 204 invoking `run_vector_1` with `"jnf"` and `"fif"`.

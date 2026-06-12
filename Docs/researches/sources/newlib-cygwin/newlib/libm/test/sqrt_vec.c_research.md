# Research: sources/newlib-cygwin/newlib/libm/test/sqrt_vec.c

## Purpose

`sqrt_vec.c` provides the Newlib libm test vector for `sqrt`. It defines expected input/output bit patterns for many double-precision square-root cases and exposes a small wrapper, `test_sqrt`, that asks the generic vector runner to execute the table against the C library `sqrt` implementation.

## Important APIs and Data Structures

- `#include "test.h"` supplies `one_line_type`, `run_vector_1`, the test-mode parameter convention, and any declarations needed for `sqrt`.
- `one_line_type sqrt_vec[]` is the central data table. Each row contains metadata, `__LINE__`, two 32-bit words for the expected double result, and two 32-bit words for the input double.
- The first numeric fields in each row are harness metadata. In this file they are commonly `{64, 0, 123, ...}` for ordinary successful results and `{64, 13, 37, ...}` for negative-domain cases that expect the encoded result `0x40500000, 0x00000000` shown in comments as `64.0000`.
- A final `0` terminates the vector.
- `test_sqrt(m)` invokes `run_vector_1(m, sqrt_vec, (char *)(sqrt), "sqrt", "dd")`, binding the table to the unary double-to-double math function under test.

## Control Flow

The executable path is intentionally thin. `test_sqrt` receives a harness mode argument `m` and delegates all iteration to `run_vector_1`. The runner walks `sqrt_vec[]` until the sentinel, decodes each input double from the stored high/low words, calls `sqrt`, and compares the actual double result against the expected high/low words according to the metadata and the `"dd"` signature.

The vector covers negative inputs from about `-1.2` up through negative special samples and larger negative values, zero, dense positive samples near zero through about `1.19`, angle-like constants such as pi multiples, and broader positive values up to roughly `29.5`. Comments document each row as `expected=f(input)`, making the bit-pattern rows auditable without decoding the hex manually.

## Dependencies

This file depends directly on `test.h` and on the standard math function `sqrt`. It assumes the harness understands `one_line_type`, the sentinel format, the metadata fields, and the `"dd"` function signature. It also depends on IEEE-style double layout as represented by paired 32-bit hexadecimal words and on the target's handling of invalid-domain `sqrt` calls for negative inputs.

## Integration Points

`test_sqrt` is the integration hook used by the libm test driver. The generic runner receives the function pointer cast to `char *`, the symbolic function name `"sqrt"` for diagnostics, and the `"dd"` signature to indicate one double input and one double result. The data table integrates with the same vector-runner infrastructure used by neighboring libm vector files, so compatibility is governed by `one_line_type` and `run_vector_1`.

## Risks

- Negative-input rows encode a harness-specific expected value and metadata rather than an obvious NaN literal; changing invalid-domain handling in the runner or libm may require careful interpretation.
- The function pointer is cast through `char *`, an old test-harness idiom that can be non-portable under strict modern C diagnostics.
- Expected results are bit-level constants, so small changes in rounding, target precision mode, or double word ordering can cause failures.
- The sentinel is a bare `0`; corruption or removal can make the runner overrun the array.
- The old-style `test_sqrt(m)` definition relies on legacy C function syntax and external declarations from `test.h`.

## Test and Build Signals

Build signals include successful compilation with `test.h`, recognition of `one_line_type`, and availability of `sqrt` and `run_vector_1`. Runtime signals are exact vector pass results from `run_vector_1`, including correct results for zero, dense fractional inputs, representative constants, larger positive inputs, and expected invalid-domain behavior for negative inputs. Diagnostics should point to the row's `__LINE__`, the function name `sqrt`, and the decoded input/output double words.

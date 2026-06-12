# Research: sources/newlib-cygwin/newlib/libm/test/atanhf_vec.c

## Purpose

This file supplies the single-precision `atanhf` vector table for the Newlib libm test suite. It is the float counterpart to `atanh_vec.c`, covering normal finite results inside `(-1, 1)` and expected domain/exception behavior at or outside the mathematical boundary.

The table spans values near zero, values approaching `+/-1`, selected `pi`-related values, and larger out-of-domain magnitudes. It checks single-precision rounding for valid inputs and verifies that invalid inputs are routed through the harness's exceptional-result path.

## Important APIs/Data Structures

`one_line_type atanhf_vec[]` holds the test rows. Each row includes harness metadata, `__LINE__`, two words for the expected result/status payload, and two words for the input.

For normal rows, the first metadata field varies by case and the following fields are usually `0, 123`. Exceptional rows use second and third metadata fields such as `13, 37` or `15, 39`, with the expected payload words `0x40500000, 0x00000000` shown in comments as `64.0000`. The exact meaning of those metadata codes is external to this source.

The wrapper `test_atanhf(m)` calls `run_vector_1(m, atanhf_vec, (char *)(atanhf), "atanhf", "ff");`. The `"ff"` signature identifies a float-returning, one-float-argument test.

## Control Flow

The file has a static-table shape: include `test.h`, define `atanhf_vec`, terminate it with `0,};`, and define the wrapper.

At runtime, `test_atanhf(m)` gives the table and function pointer to `run_vector_1`. The runner decodes each input according to `"ff"`, calls `atanhf`, then validates either a normal float result or the expected exceptional behavior encoded in the row metadata. The sentinel stops iteration.

## Dependencies

The source depends on `test.h` for the vector type, runner declaration, and metadata semantics. It depends on `atanhf` being available from libm at link time.

The file performs no local exception checks and includes no math headers directly. Reconstructing float values from the word pairs and interpreting the exceptional metadata are responsibilities of the shared test harness.

## Integration Points

The integration point is `test_atanhf`, which connects `atanhf_vec` to the `atanhf` symbol, reports the name `"atanhf"`, and supplies the `"ff"` signature.

The table also integrates with the harness's domain-error model. Rows with metadata such as `13, 37` or `15, 39` must be interpreted differently from ordinary comparison rows, especially at boundary inputs around `+/-1`.

## Risks

Single-precision boundary behavior near `+/-1` is sensitive. The file contains both in-domain large finite results and out-of-domain exceptional rows, so small changes to input encodings or metadata can change the expected behavior class.

The first metadata field is not uniform; it ranges from low values through larger tolerances depending on the row. Copying values from the double table or normalizing them mechanically would lose intended per-case comparison behavior.

As with the other vector files, comments are approximate and sometimes represent harness payloads rather than mathematical results. The hex words and metadata are the authoritative test data.

## Test/Build Signals

Static inspection found 284 `__LINE__` entries and a terminating `0` sentinel. The wrapper at the end calls `run_vector_1` with `atanhf_vec`, `atanhf`, the name `"atanhf"`, and signature `"ff"`.

Successful build requires `test.h`, `one_line_type`, `run_vector_1`, and the `atanhf` libm symbol. Successful execution requires both normal float comparisons and exceptional-domain rows to match the harness expectations.

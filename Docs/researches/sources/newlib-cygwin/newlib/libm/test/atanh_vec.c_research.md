# Research: sources/newlib-cygwin/newlib/libm/test/atanh_vec.c

## Purpose

This file is the double-precision `atanh` vector source for Newlib libm testing. It validates both normal inverse-hyperbolic tangent results inside the mathematical domain and domain-error behavior outside `[-1, 1]`.

The table includes dense values below, near, and above the domain boundaries. In-domain values produce finite signed results that grow rapidly near `+/-1`. Out-of-domain rows encode a placeholder result value of `64.0000` in the comments and use distinct metadata fields such as `13, 37`, indicating that the harness is expected to check exceptional/domain behavior rather than a normal finite comparison.

## Important APIs/Data Structures

`one_line_type atanh_vec[]` is the vector table. Each row contains metadata, `__LINE__`, two hexadecimal words for the expected result/status payload, and two hexadecimal words for the input.

Ordinary in-domain rows generally use metadata shaped like `64, 0, 123`. Domain or exceptional rows use metadata shaped like `64, 13, 37` and encode `0x40500000, 0x00000000`, printed by comments as `64.0000`. The source itself does not define what `13` and `37` mean; that interpretation belongs to `run_vector_1` and `test.h`.

The wrapper is `test_atanh(m)`, which calls `run_vector_1(m, atanh_vec, (char *)(atanh), "atanh", "dd");`. The `"dd"` signature identifies a double-returning, one-double-argument function.

## Control Flow

The file initializes the static table and terminates it with `0,};`. There is no local conditional logic for domain handling.

Runtime control starts at `test_atanh(m)`, which delegates to `run_vector_1`. The harness iterates the rows, decodes one double input per row, calls `atanh`, and compares either a normal result or an expected exceptional condition according to the row metadata. Iteration stops at the sentinel.

## Dependencies

The direct dependency is `test.h`, which defines `one_line_type`, `run_vector_1`, and the metadata semantics for ordinary and exceptional rows. The file also depends on the libm `atanh` symbol.

No local helper computes `atanh`, checks errno, or evaluates floating-point exceptions. All status checking is centralized in the harness.

## Integration Points

The exported wrapper `test_atanh` integrates the table into the broader libm vector test suite. The table name `atanh_vec`, the displayed test name `"atanh"`, and the `"dd"` signature string are the important binding points.

The domain-error rows are an integration point with the harness's exception/status model. The metadata must stay paired with the encoded placeholder result and input values, otherwise an expected domain error could be misread as a normal numeric comparison.

## Risks

Boundary handling is the main behavioral risk. Inputs at or beyond `+/-1` are mathematically singular or invalid for `atanh`, and this table encodes those cases differently from ordinary finite comparisons. Any regeneration or manual edit must preserve both the input word pairs and the exceptional metadata.

The comments are approximate summaries, not a precise oracle. For exceptional rows, the comment's `64.0000` is a harness payload marker rather than the mathematical value of `atanh`.

The wrapper uses legacy no-return-type C syntax. That is consistent with the local vector-file pattern but may require permissive compiler settings.

## Test/Build Signals

Static inspection found 284 `__LINE__` vector entries and a terminating `0` sentinel. The source has 288 lines, matching the generated vector-file shape used by the neighboring `atan` and `atanf` tests.

Successful build requires `test.h`, `run_vector_1`, `one_line_type`, and `atanh`. Successful execution is not just numeric agreement for in-domain rows; it also requires the harness to recognize the `13, 37` style rows as expected domain/exception cases.

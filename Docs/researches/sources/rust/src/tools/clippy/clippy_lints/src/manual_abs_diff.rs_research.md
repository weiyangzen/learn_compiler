# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_abs_diff.rs

## Purpose
This file implements `MANUAL_ABS_DIFF`, detecting `if`/`else` subtraction patterns that compute an absolute difference and suggesting `.abs_diff(...)`.

## Important APIs/Data Structures
`ManualAbsDiff` stores MSRV configuration. The pass uses `are_ty_eligible` to accept primitive integers or `Duration`, `is_sub_expr` to validate branch subtraction order, and `is_unsuffixed_numeral_lit` to improve suggestion receiver choice.

## Control Flow
`check_expr` matches an `if` expression with an `else`, a comparison condition (`>`, `>=`, `<`, `<=`), eligible operand types, and branches of the form `a - b` and `b - a`. For signed integers, branch expressions must cast the subtraction to the corresponding unsigned type. It then suggests `a.abs_diff(b)`, dereferencing `b` as needed for reference types and lowering applicability if branch comments are present.

## Dependencies
It uses `higher::If`, MSRV gates for integer and `Duration::abs_diff`, type/reference peeling, expression equivalence, snippet suggestions, comment detection, and Rust binary expression HIR.

## Integration Points
Standalone late lint pass. It uses configuration from `Conf::msrv` and reports a lint declared in this file.

## Risks
Semantic equivalence depends on type eligibility, signed integer casts, and side-effect-free comparison/branch expressions. The code relies on expression equivalence rather than full value-flow analysis.

## Test/Build Signals
Tests should cover unsigned integers, signed integers with unsigned casts, `Duration`, references, comparison direction variants, comments, unsuffixed numeric literals, unsupported types, and MSRV gating.

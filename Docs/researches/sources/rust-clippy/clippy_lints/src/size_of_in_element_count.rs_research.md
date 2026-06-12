# Research: sources/rust-clippy/clippy_lints/src/size_of_in_element_count.rs

## Purpose
Implements the `SIZE_OF_IN_ELEMENT_COUNT` correctness lint. It detects calls where pointer/slice APIs expect a count of elements but receive byte counts such as `size_of::<T>() * n`.

## Important APIs/Data Structures
The lint uses helper `get_size_of_ty` to find `size_of` or `size_of_val` calls inside multiplication, division, and casts, with an `inverted` flag so division by a size can cancel rather than count. `get_pointee_ty_and_count_expr` recognizes free functions and methods whose final argument is an element count.

## Control Flow
`check_expr` identifies relevant pointer/slice calls, extracts the pointee type and count expression, ignores `u8` pointees, then checks whether the count expression contains `size_of` for the same type. Matching cases emit a help diagnostic explaining that the API already multiplies by element size.

## Dependencies
The lint depends on rustc HIR expressions, type checking, diagnostic names for memory and pointer functions, raw-pointer type inspection, and Clippy diagnostic helpers.

## Integration Points
It covers both free functions such as `ptr::copy_nonoverlapping` and pointer methods like `add`, `offset`, `copy_to`, and `copy_from_nonoverlapping`. It is type-aware so it only warns when the `size_of` type matches the pointee type.

## Risks
The expression parser is intentionally shallow and may miss equivalent arithmetic hidden behind variables or helper functions. It also avoids warning for `u8`, where byte count and element count are equivalent.

## Test/Build Signals
No inline tests are present. UI tests should cover all recognized function/method families, matching and mismatching `size_of` types, `u8` exemptions, multiplication/division/cast forms, and `size_of_val`.

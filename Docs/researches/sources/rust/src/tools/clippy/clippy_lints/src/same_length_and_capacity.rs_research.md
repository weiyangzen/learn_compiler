# Research: sources/rust/src/tools/clippy/clippy_lints/src/same_length_and_capacity.rs

## Purpose
Implements `SAME_LENGTH_AND_CAPACITY`, warning when `Vec::from_raw_parts` or `String::from_raw_parts` receives the same expression for length and capacity.

## Important APIs/Data Structures
The pass compares the second and third call arguments with `eq_expr_value`. It identifies the called associated function by `QPath::TypeRelative` and `from_raw_parts`.

## Control Flow
`check_expr` matches calls with at least three args, verifies equal length/capacity expressions, resolves the receiver type, and emits different help for `Vec` and `String`.

## Dependencies
Uses Clippy expression equality, rustc HIR call/path nodes, diagnostic/lang item checks for `Vec` and `String`, and diagnostics with help.

## Integration Points
Late expression lint for unsafe raw-parts APIs. It does not validate the surrounding `unsafe` block; it focuses only on call argument semantics.

## Risks
Using the same expression can be intentional for exactly-full buffers, so this pedantic lint warns rather than rewrites. Equality comparison must avoid false matches across different contexts.

## Test/Build Signals
Tests should cover `Vec` and `String`, identical and non-identical expressions, aliases/imports, unsafe blocks, macro spans, and calls with additional generic/type syntax.

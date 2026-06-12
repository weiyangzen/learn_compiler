# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_assert_eq.rs

## Purpose
This file implements `MANUAL_ASSERT_EQ`, detecting `assert!(a == b)`, `assert!(a != b)`, and debug equivalents that can use `assert_eq!`, `assert_ne!`, `debug_assert_eq!`, or `debug_assert_ne!`.

## Important APIs/Data Structures
`EqKind` captures equality versus inequality and provides the macro-name postfix. The pass uses `find_assert_args`, `PanicCall`, constant evaluation, trait checks, and span context mapping.

## Control Flow
For each expression, the pass finds a root `assert!` or `debug_assert!` macro call, skips const contexts, extracts the assertion condition, and rejects user-written panic messages. It then requires a non-expanded binary equality/inequality condition. Both operand types must implement `Debug` and not be raw pointers. For inequality, both sides must be non-constant to keep the richer `assert_ne!` output useful. It emits a multipart suggestion that appends `_eq`/`_ne` to the macro name and replaces the comparison operator span with `, `.

## Dependencies
It uses macro diagnostic names, assert argument parsing, `implements_trait`, constant evaluation, const-context detection, span context walking, and HIR binary operators.

## Integration Points
Standalone late lint pass. It complements `manual_assert.rs` by improving existing assert macros rather than replacing `if panic`.

## Risks
The check avoids custom messages and raw pointers to reduce unhelpful diagnostics. Span mapping can fail in macro contexts, falling back to help text. Inequality constant filtering is a policy choice that creates false negatives.

## Test/Build Signals
Tests should cover assert/debug_assert, equality/inequality, custom messages rejection, const contexts, Debug trait absence, raw pointers, constant inequality operands, and span fallback behavior.

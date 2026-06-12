# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/cmp_owned.rs

## Purpose

Detects comparisons that allocate or create owned values only to immediately compare them, such as `x.to_string() == y` when `x` or `*x` can be compared directly.

## Important APIs/Data Structures

`check` dispatches comparison binary expressions to `check_op` for both sides. `EqImpl` records whether `PartialEq` is implemented in either direction. `symmetric_partial_eq` queries trait implementations for the two candidate operand types.

## Control Flow

`check_op` recognizes `ToString`/`ToOwned` method calls and `String::from`/`From::from` style calls, computes whether the argument or its builtin deref can compare to the other side, and builds a replacement. If the other side is explicitly dereferenced, the lint only labels the allocation span because the safe rewrite is less direct.

## Dependencies

Depends on Clippy diagnostics, snippets, diagnostic names for `ToString`, `ToOwned`, `from_str_method`, and `from_fn`, trait queries via `implements_trait`, and rustc type checking.

## Integration Points

Called by `Operators::check_expr` for each binary comparison. It integrates with `PartialEq` trait lookup rather than hard-coding String-specific comparisons.

## Risks

Suggestions depend on trait direction and snippet recovery, so unusual `PartialEq` implementations or macro spans can reduce applicability. The lint skips cases where direct comparison is not implemented.

## Test/Build Signals

Expected signals are UI tests for `cmp_owned`, including reversed operands, deref suggestions, `String::from`, non-Copy `From::from`, and custom `PartialEq` implementations.

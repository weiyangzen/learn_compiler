# Research: sources/rust-clippy/clippy_lints/src/redundant_slicing.rs

## Purpose
This file implements `REDUNDANT_SLICING` and `DEREF_BY_SLICING`. It detects full-range slicing like `&x[..]` that either does nothing or should be expressed as a dereference/reborrow.

## Important APIs/Data Structures
The pass uses static `(Lint, message)` pairs to select the appropriate lint. It relies on type ref peeling, expression adjustments, parent precedence, `RangeFull` recognition, and deref-target normalization.

## Control Flow
`check_expr` looks for address-of expressions whose addressee is an index expression with `RangeFull`. It compares the peeled expression type to the indexed type and computes how many dereferences or reborrows are needed. If types differ, it checks whether deref target projection matches the result type. It then suggests the original indexed expression with `*`, `&*`, or `&mut *` as needed.

## Dependencies
Dependencies include `clippy_utils` diagnostics, parent expression lookup, snippets, type ref peeling, rustc adjustments, lang items, type normalization, and parser precedence.

## Integration Points
It is a late expression lint over borrow/index patterns. It uses rustc type adjustments to distinguish implicit mutable reborrows from purely redundant slicing.

## Risks
Custom `Index<RangeFull>` implementations can have nontrivial behavior. The lint avoids some impossible reference-return cases but still relies on type comparisons and may be conservative around deref projection.

## Test/Build Signals
Tests should cover immutable/mutable slices, reborrows, deref coercions, precedence requiring parentheses, custom indexing, macro spans, and adjustment-driven cases. Build risks include type adjustment and normalization API changes.

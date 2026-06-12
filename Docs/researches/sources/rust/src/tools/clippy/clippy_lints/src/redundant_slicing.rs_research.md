# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_slicing.rs

## Purpose
Implements `REDUNDANT_SLICING` and `DEREF_BY_SLICING`, detecting full-range slicing such as `&x[..]` that can be removed or replaced by dereferencing/reborrowing.

## Important APIs/Data Structures
Static lint/message pairs distinguish redundant slicing from deref-by-slicing. The pass uses reference-depth peeling, parent precedence, adjustment inspection, and deref target projection checks.

## Control Flow
`check_expr` matches references to index expressions where the index is `RangeFull`. If the resulting type equals the indexed type, it computes needed derefs/reborrows and suggests the original expression. If the slice type equals the `Deref::Target`, it suggests an explicit dereference form.

## Dependencies
Uses Clippy source snippets, parent-expression lookup, type reference peeling, rustc adjustments, lang items for `RangeFull` and `Deref::Target`, type normalization, and expression precedence.

## Integration Points
Runs as a late expression lint and relies on type checking to separate no-op slicing from deref coercions and reborrows.

## Risks
Custom `Index<RangeFull>` implementations may have side effects or nontrivial behavior. Mutability, parenthesization, reference counts, and auto-borrow adjustments must be handled carefully.

## Test/Build Signals
Tests should cover immutable/mutable references, nested refs, deref targets, parent precedence requiring parentheses, custom index implementations, macro spans, and adjustment-driven reborrows.

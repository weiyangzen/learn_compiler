# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/duplicated_attributes.rs

## Purpose
This helper implements duplicate attribute detection for crate and item attributes.

## Important APIs/Data Structures
`check(cx, attrs)` is the public function. Internally, `emit_if_duplicated` records paths in an `FxHashMap<String, Span>`, and `check_duplicated_attr` recursively builds qualified keys through nested meta items.

## Control Flow
The checker skips expanded attributes and selected exceptions such as `doc`, `cfg_attr_trace`, `rustc_on_unimplemented`, and `reason`. It handles word, list, and name-value meta items, emitting a note pointing to the first definition when a duplicate key appears.

## Dependencies
It depends on parent lint constants, Clippy diagnostics, `itertools::Itertools`, rustc AST meta items, rustc pretty path formatting, `FxHashMap`, spans, and symbols.

## Integration Points
`attrs/mod.rs` invokes it for crate attributes and individual item attributes in the post-expansion early pass.

## Risks
The duplicate key model is string-based and intentionally does not fully solve conditional `cfg_attr` equivalence. Exception lists must track attributes where duplicate nested keys are expected.

## Test/Build Signals
Tests should include simple duplicates, nested duplicates, name-value duplicates, exceptions, expanded attributes, crate attrs, and item attrs.

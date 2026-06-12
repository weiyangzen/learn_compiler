# Research: sources/rust-clippy/clippy_lints/src/large_const_arrays.rs

## Purpose
`large_const_arrays.rs` implements `LARGE_CONST_ARRAYS`. It warns when a large array is defined as `const`, because const values are inlined at each use and a `static` item is usually more appropriate.

## Important APIs/data structures
`LargeConstArrays` stores `maximum_allowed_size` from `Conf.array_size_threshold`. It inspects const item types and uses layout information to compute `element_count * element_size`.

## Control flow
`check_item` filters to non-generic, non-expanded `ItemKind::Const`. It resolves the item type, requires an array type, normalizes the length constant, obtains element layout size, and compares total bytes against the configured threshold. If too large, it computes the source span of the `const` keyword immediately before the ident and suggests replacing it with `static`.

## Dependencies
The lint depends on rustc type queries, constant length normalization, layout queries, HIR item metadata, byte-position span construction, and diagnostics.

## Integration points
`lib.rs` registers it as a late pass. It is paired conceptually with `large_stack_arrays`, but targets item-level const arrays rather than local stack allocations.

## Risks
Generic const items are skipped because statics cannot have generics. Span construction assumes conventional source placement of the `const` keyword before the identifier. Layout failures suppress the lint.

## Test/build signals
Tests should cover threshold boundaries, element size multiplication, generic consts, macro expansions, formatting around `const`, and arrays with unevaluable lengths. Build risks include const normalization and layout API changes.

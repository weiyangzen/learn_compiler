# Research: sources/rust-clippy/clippy_lints/src/zero_sized_map_values.rs

## Purpose

`zero_sized_map_values.rs` implements the `ZERO_SIZED_MAP_VALUES` pedantic lint. It warns when `HashMap` or `BTreeMap` value types are zero-sized, because such maps often communicate set semantics better as `HashSet` or `BTreeSet`.

## Important APIs and Data Structures

- `ZeroSizedMapValues` is a `LateLintPass`.
- `check_ty()` inspects HIR type nodes and converts them to semantic types.
- `in_trait_impl()` suppresses linting inside trait impl signatures.

## Control Flow

For each non-expanded HIR type outside trait impl context, `check_ty()` resolves the type, checks whether it is `HashMap` or `BTreeMap`, extracts the second generic argument, rejects incomplete or escaping type information, computes layout, and reports if the value type is zero-sized.

## Dependencies

The lint depends on Clippy type conversion helpers, diagnostic names for standard map types, rustc layout computation, type-visitor predicates for unresolved parameters and escaping bound vars, HIR parent traversal, and diagnostic helpers.

## Integration Points

It integrates with late type traversal and rustc layout information. It intentionally reports type signatures, including public items, as noted in the lint documentation.

## Risks

Layout computation can fail for incomplete or complex types, so the lint has guards to avoid compiler delayed bugs. Private-field ZSTs may not be replaceable with sets without losing construction semantics. Trait impl suppression avoids signature mismatch problems but creates false negatives.

## Test and Build Signals

Tests should cover `HashMap<K, ()>`, `BTreeMap<K, PhantomData<_>>`, non-ZST values, aliases or associated types with incomplete information, trait impl signatures, public APIs, and escaping bound vars. Build signals include map diagnostic names and layout API compatibility.

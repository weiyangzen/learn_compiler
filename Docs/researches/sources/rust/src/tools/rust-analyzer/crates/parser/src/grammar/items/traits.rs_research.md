# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/items/traits.rs

## Purpose
This file parses trait items, trait aliases, impl blocks, associated item lists, and impl target types. It handles generic params, bounds, where clauses, negative impls, const impl markers, and ambiguity between generic parameter lists and qualified paths.

## Important APIs and data structures
- `trait_` parses trait declarations and trait aliases.
- `impl_` parses impl blocks.
- `assoc_item_list` parses `{ ... }` contents for traits and impls.
- `impl_type` parses a trait or type position in impl syntax.
- `not_a_qualified_path` uses lookahead to distinguish `impl<T>` generics from qualified paths.

## Control flow
Trait parsing reads name/generics, then either trait alias `= bounds where? ;` or optional supertrait bounds, where clause, and associated item list. Impl parsing consumes optional generic params, optional `const`, optional negative `!`, the first impl type, optional `for` target type, where clause, and associated item list. Associated item lists parse inner attributes and delegate each member to `item_or_macro`.

## Dependencies
The module depends on generic params, types, attributes, shared item parsing, and error helpers.

## Integration points
`items.rs` dispatches trait and impl items here. Reparser selection uses `assoc_item_list` when the parent node is `IMPL` or `TRAIT`. Associated items reuse general item parsing with `is_in_extern = false`.

## Risks
The `<...>` ambiguity at the start of impls is subtle and relies on lookahead heuristics. Negative impl and never-type-like `impl ! {}` forms need careful disambiguation. `impl_type` intentionally errors on nested `impl`, affecting recovery for malformed impl headers.

## Test/build signals
Inline tests cover trait items, trait aliases, impls, associated items, generic impl params, negative impls, and invalid impl types. Parser fixtures around impl headers and associated items are important regression signals.

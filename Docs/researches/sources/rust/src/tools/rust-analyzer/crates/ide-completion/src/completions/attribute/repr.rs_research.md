# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/repr.rs

## Purpose
This module completes representation hints inside `#[repr(...)]`.

## Important APIs/data structures
- `complete_repr` is the entry point.
- `ReprCompletion` stores label, snippet, lookup key, and mutually exclusive `collides` entries.
- `REPR_COMPLETIONS` contains alignment, packing, transparency, C representation, and integer representation options.

## Control flow
For each representation option, the function scans existing expressions for path expressions or call expressions and compares their names against the option lookup/label plus collision list. Non-conflicting options are emitted as `BuiltinAttr` items, with lookup and snippet metadata when provided.

## Dependencies
It depends on syntax expressions and shared completion item/context types.

## Integration points
`attribute.rs` calls this for known `repr` attribute input. It prevents incompatible repr combinations from being suggested together.

## Risks
The static table appears to contain `i28` where Rust integer reprs would normally include `i128`; the collision lists reference `i128`, so this is a concrete metadata risk. Collision behavior is hard-coded and must be kept in sync with Rust attribute rules. Existing-expression parsing handles only path and call forms.

## Test/build signals
No inline tests are present. Targeted tests should verify all integer reprs, collisions for `transparent`, `align`, and `packed`, and snippet insertion for `align`.

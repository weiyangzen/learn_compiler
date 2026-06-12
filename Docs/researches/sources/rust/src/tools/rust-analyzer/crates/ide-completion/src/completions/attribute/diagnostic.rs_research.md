# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/diagnostic.rs

## Purpose
This module completes keys inside `#[diagnostic::on_unimplemented(...)]`.

## Important APIs/data structures
- `complete_on_unimplemented` is the entry point.
- `ATTRIBUTE_ARGS` contains `label`, `message`, and `note` completions with snippets.
- It reuses the parent module's `AttrCompletion` structure.

## Control flow
The function scans existing argument expressions for bare paths or assignment-left-hand paths. It suppresses already-used keys except `note`, which may repeat. Remaining attribute arguments are emitted as `BuiltinAttr` items with lookup keys and snippets when snippet support exists.

## Dependencies
It depends on syntax expression forms (`PathExpr`, assignment `BinExpr`) and the shared completion item/context types.

## Integration points
`attribute.rs` dispatches here when completing input for `diagnostic::on_unimplemented`. The output feeds the same attribute completion accumulator.

## Risks
Only simple key syntaxes are recognized, so complex or malformed token trees can fail to suppress duplicates. The repeatable-key rule is special-cased only for `note`.

## Test/build signals
No inline tests are present. Useful tests would cover duplicate suppression, repeatable notes, snippets, and assignment-form parsing.

# Research: sources/rust/src/tools/rustfmt/src/parse/macros/cfg_match.rs

## Purpose
This file parses item-position `cfg_match!` macro bodies enough to extract `mod` items for recursive module resolution.

## Important APIs/data structures
`parse_cfg_match` is the exported panic-safe entry point. `parse_cfg_match_inner` reads matcher arms and collects module items from their brace bodies.

## Control flow
The inner parser rejects expression-position bodies starting with `{`, then loops over match arms. Each arm parses either `_` or an attribute item, expects `=> {`, parses items until `}`, records module items, and continues until EOF.

## Dependencies
It depends on `build_stream_parser`, `ParseSess`, rustc token kinds, `parse_attr_item`, and `parse_item`.

## Integration points
`modules/visitor.rs` uses this to discover module declarations inside `cfg_match!`, and `modules.rs` then resolves those modules like regular external modules.

## Risks
Expression-position `cfg_match!` is explicitly unsupported. Parse errors are represented as static strings and normally logged by callers, so unsupported syntax can reduce recursive formatting coverage without failing the entire run.

## Test/build signals
Good tests include `_ =>` arms, cfg attribute arms, modules in multiple arms, expression-position rejection, and malformed arm recovery.

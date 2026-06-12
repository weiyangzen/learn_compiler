# Research: sources/rustfmt/src/parse/macros/cfg_match.rs

## Purpose
This file parses item-position `cfg_match!` macro bodies enough to extract module declarations from each arm.

## Important APIs/Data Structures
`parse_cfg_match` is the public panic-safe wrapper. `parse_cfg_match_inner` walks arms and returns collected `ast::Item` module declarations.

## Control Flow
The parser rejects expression-position syntax that starts with an open brace. For each arm it parses either `_` or an attribute item, requires `=>`, requires an opening brace, parses items until the closing brace, and keeps only `ItemKind::Mod` entries.

## Dependencies
It uses rustc AST/token/parser APIs, `build_stream_parser`, `ParseSess`, and `catch_unwind`.

## Integration Points
`modules/visitor.rs` invokes this for recognized `cfg_match!` macro calls; `modules.rs` then treats the returned module items as candidates for external module resolution.

## Risks
Expression-position `cfg_match!` is explicitly unsupported. The parser does not expand cfg logic; it conservatively sees all arms. Malformed items cancel diagnostics and reset parser error counts before returning an error string.

## Test/Build Signals
No local tests are included. Useful fixtures include wildcard arms, cfg attribute arms, module declarations in multiple arms, expression-position rejection, and malformed body recovery.

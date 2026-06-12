# Research: sources/rustfmt/src/parse/macros/cfg_if.rs

## Purpose
This file parses the token body of `cfg_if!` macros enough to recover module declarations inside conditional branches.

## Important APIs/Data Structures
`parse_cfg_if` is the public entry point returning `Result<Vec<ast::Item>, &'static str>`. `parse_cfg_if_inner` implements the token walk using a rustc parser built from the macro token stream.

## Control Flow
The parser loops through `if #[cfg] { ... } else ...` branches. For `if` branches it consumes the `if` keyword and one attribute, then parses items inside braces. Only `ast::ItemKind::Mod` items are collected. It accepts final `else { ... }` by disabling the next `if cfg` parse when the token after `else` is not `if`.

## Dependencies
It depends on rustc AST/token/parser APIs, `build_stream_parser`, and `ParseSess`. Panic protection is provided by `catch_unwind`.

## Integration Points
`modules/visitor.rs` calls this parser from `CfgIfVisitor`, and `modules.rs` then resolves discovered module declarations.

## Risks
This is not a full macro expansion. It assumes a `cfg_if!` grammar shape and one parseable attribute before each block. Parse errors are converted to static strings after canceling diagnostics and resetting parser error counts in item failures.

## Test/Build Signals
No local tests exist. Signals should include `cfg_if!` with `if`/`else if`/`else` branches, module declarations with `#[path]`, malformed branch contents, and panic-free behavior on unsupported tokens.

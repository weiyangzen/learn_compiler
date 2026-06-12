# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/validation.rs

## Purpose
Implements syntax validations that are outside the parser grammar and appends `SyntaxError` diagnostics to parsed trees.

## Important APIs/data structures
`validate(root, errors)` dispatches by AST node. Validators cover literal unescaping, const mutability, block inner attributes, numeric tuple-field names, visibility restrictions, endless inclusive ranges, path keyword placement, trait object ambiguity/dangling bounds, macro_rules visibility, and invalid let expressions. `validate_block_structure` asserts brace invariants for debug use.

## Control flow
The validator walks all descendants and uses `match_ast!` to call specific checks. Literal checks call `rustc_literal_escaper`; path and trait-object checks inspect parents, previous tokens, bound lists, and trivia-skipped neighbors.

## Dependencies
Uses `itertools`, rowan `Direction`, `rustc_literal_escaper`, local AST/syntax APIs, `SyntaxError`, `TextSize`, `T`, `algo`, and submodule `block`.

## Integration points
`Parse::errors` invokes this after parser and lexer errors. Fixtures under `test_data/parser/validation` encode expected diagnostics.

## Risks
Some checks are noted as context-dependent parse errors modeled as validation. Raw string and doc-comment attachment validations are incomplete. Proc-macro compatibility affects trait-impl visibility validation.

## Test/build signals
`validation_tests` parse every validation fixture, assert errors, and compare debug dumps to `.rast` files.

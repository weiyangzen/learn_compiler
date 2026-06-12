# Research: sources/rust/src/tools/rust-analyzer/crates/cfg/src/cfg_expr.rs

## Purpose
This file defines the AST-independent representation of Rust `#[cfg(...)]` predicates and the parsers that lower token trees or syntax AST nodes into that representation.

## Important APIs/Data Structures
`CfgAtom` represents either a flag such as `test` or a key-value pair such as `target_os = "linux"`. `CfgExpr` represents `Invalid`, `Atom`, `All`, `Any`, and `Not`. Public parsing APIs are `CfgExpr::parse`, `parse_from_iter`, and `parse_from_ast` behind features. `fold` evaluates an expression by querying atoms through a callback.

## Control Flow
Token-tree parsing consumes identifiers, optional equals-literal pairs, and subtrees for `all`, `any`, and `not`, eating comma separators between predicates. AST parsing pattern matches `CfgPredicate` nodes, handles string literal values, and validates `not` has exactly one inner predicate. Evaluation recursively folds boolean operators and returns `None` for invalid expressions.

## Dependencies
The file depends on `intern::Symbol`; optional `tt` for token-tree parsing; optional `syntax` for AST parsing; and `arbitrary` only under tests.

## Integration Points
`cfg/src/lib.rs` re-exports `CfgAtom` and `CfgExpr`. `dnf.rs` consumes `CfgExpr` to build DNF explanations. Tests compare token-tree and AST parsing to keep both paths equivalent.

## Risks
Token-tree parsing of key-value atoms interns literal text directly, while AST parsing unescapes string tokens through syntax APIs; subtle differences can create mismatches. Invalid predicates must remain non-panicking because cfg attributes may be malformed in edited code. `not` parsing from token trees currently takes one parsed subexpression and does not enforce an empty remainder as strictly as AST parsing.

## Test/Build Signals
`test_cfg_expr_parser` in `tests.rs` checks basic flags, trailing commas, `not`, invalid composites, and key-value parsing through both parser front ends. Fuzz-style tests indirectly ensure DNF can consume arbitrary expressions.

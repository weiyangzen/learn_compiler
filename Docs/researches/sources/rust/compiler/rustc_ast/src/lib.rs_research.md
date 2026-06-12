# Research: sources/rust/compiler/rustc_ast/src/lib.rs

## Purpose

`lib.rs` is the crate root for `rustc_ast`, declaring the unstable Rust AST API, crate-level feature gates, public modules, utility submodules, and top-level re-exports.

## Important APIs and Data Structures

- Crate feature gates: `associated_type_defaults`, `deref_patterns`, `iter_order_by`, and `macro_metavar_expr`.
- Recursion limit is set to `256`.
- Public utility namespace: `util::{case, classify, comments, literal, parser, unicode}`.
- Public modules: `ast`, `ast_traits`, `attr`, `entry`, `expand`, `format`, `mut_visit`, `node_id`, `token`, `tokenstream`, and `visit`.
- Re-exports all public AST definitions from `ast` plus selected traits/wrapper from `ast_traits`.

## Control Flow

The file has no runtime control flow. It establishes module visibility and the public surface of the crate.

## Dependencies

Dependencies are implicit through declared modules and crate features. `rustc_ast` relies on internal compiler crates referenced by those modules, but this file itself only declares modules and re-exports.

## Integration Points

Other compiler crates import AST types directly from `rustc_ast` because `lib.rs` re-exports `ast::*`. The utility modules support parser, literal, comment, and Unicode handling. The public module tree defines where macro expansion, visitor, token, and attribute APIs are found.

## Risks

The crate API is explicitly unstable. Changing module visibility or re-exports can break many internal compiler users. Feature-gate changes may affect whether this crate builds on the compiler bootstrap toolchain. Recursion limit changes can expose macro expansion depth issues.

## Test and Build Signals

The main signal is successful compilation of `rustc_ast` and downstream compiler crates. Doctest configuration denies warnings, so documentation examples and module docs must remain clean when tested in compiler-doc contexts.

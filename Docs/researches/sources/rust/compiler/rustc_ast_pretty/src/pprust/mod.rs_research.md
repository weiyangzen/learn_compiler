# Research: sources/rust/compiler/rustc_ast_pretty/src/pprust/mod.rs

## Purpose

This module is the public Rust-specific pretty-printing facade. It re-exports the stateful printer implementation and provides convenient `*_to_string` helpers for common AST nodes, tokens, token streams, paths, attributes, visibility, and whole crates.

## Important APIs/Data Structures

- Public submodule `state` contains the main Rust AST printer implementation.
- Test module `tests` is enabled under `cfg(test)`.
- Re-exports include `AnnNode`, `Comments`, `PpAnn`, `PrintState`, `State`, `print_crate`, and `print_crate_as_interface`.
- Helper functions include `token_kind_to_string`, `token_to_string`, `ty_to_string`, `bounds_to_string`, `where_bound_predicate_to_string`, `pat_to_string`, `expr_to_string`, `tt_to_string`, `tts_to_string`, `item_to_string`, `assoc_item_to_string`, `foreign_item_to_string`, `stmt_to_string`, `path_to_string`, `path_segment_to_string`, `vis_to_string`, `impl_restriction_to_string`, `meta_list_item_to_string`, `attribute_to_string`, `to_string`, and `crate_to_string_for_macros`.

## Control Flow

Most helpers instantiate `State::new()` and immediately delegate to a corresponding method on `State`. `to_string` delegates to `State::to_string`, letting callers provide a closure that writes to a `State`. `crate_to_string_for_macros` prints inner attributes and then each crate item, intentionally omitting outer crate wrapping so macro-facing output is source-like.

`pat_to_string` documents a panic condition for `PatKind::Missing`, signaling that callers must not try to render placeholder patterns as real source.

## Dependencies

- `rustc_ast` supplies AST node types.
- `rustc_ast::token::{Token, TokenKind}` and `rustc_ast::tokenstream::{TokenStream, TokenTree}` support token rendering.
- `std::borrow::Cow` allows token string helpers to return borrowed or owned text.
- `state` supplies all actual printing logic used by the facade.

## Integration Points

This module is the stable entry point for compiler code that needs quick AST-to-string conversion. In the listed files, `rustc_ast_passes/src/ast_validation.rs` uses `pprust::path_to_string` and `pprust::ty_to_string` for diagnostics and uses `State` directly for where-clause suggestions. Macro-related code can use `crate_to_string_for_macros` to render crate items without full pretty-print annotations.

## Risks

The helpers create fresh printer state, so callers needing comments, annotations, or customized formatting must use `State` directly. Rendering is source-like but not necessarily identical to original source, which matters for suggestions. Any change in delegated `State` formatting can affect many diagnostics and tests. The panic contract on missing patterns must be respected by validation and diagnostic code.

## Test/Build Signals

Signals include `pprust` unit tests, compiler UI tests that assert pretty-printed suggestions, macro output tests, and any formatting-sensitive diagnostics. Build signals include the public re-export surface staying compatible with downstream compiler callers.

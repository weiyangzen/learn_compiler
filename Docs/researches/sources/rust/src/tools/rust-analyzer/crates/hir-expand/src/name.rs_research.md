# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/name.rs

## Purpose

This file defines `Name`, the interned identifier abstraction used by HIR for declarations and references. It normalizes raw identifiers and provides edition-aware display so the rest of rust-analyzer can compare names independent of spelling details while still presenting valid source text to users.

## Important APIs/Data Structures

- `Name` wraps an interned `Symbol` and a placeholder hygiene context field.
- Constructors include `new`, `new_root`, `new_tuple_field`, `new_lifetime`, `new_symbol`, `new_symbol_root`, `missing`, and `generate_new_name`.
- Query helpers include `is_missing`, `as_tuple_index`, `needs_escape`, `as_str`, `display`, `display_no_db`, `symbol`, and `is_generated`.
- `AsName` converts AST names, AST name refs, token-tree identifiers, field kinds, and built dependency names into `Name`.
- Comparison implementations allow direct equality between `Name` and interned `Symbol`.

## Control Flow

`Name::new` removes the root edition from the syntax context, strips a leading `r#`, discards the remaining context for now, and interns the normalized text. `new_lifetime` handles raw lifetime spelling by removing `r#` after the leading apostrophe. Display reverses the normalization when needed: it preserves `'static`, handles lifetime apostrophes, checks whether the symbol is a raw identifier in the target edition, and writes `r#` when required.

The `AsName` implementations provide the common lowering paths. Tuple fields become integer symbols, missing source pieces can use `Name::missing`, generated body-lowering names use `RaGeneratedName`, and ordinary AST/token names are normalized through root-context constructors.

## Dependencies

The file depends on `intern::{Symbol, sym}`, `span::{Edition, SyntaxContext}`, `syntax` AST types, `syntax::utils::is_raw_identifier`, and `base_db::BuiltDependency`. It references `ExpandDatabase` only for the display API shape; the current display implementation does not need database data.

## Integration Points

`Name` is used throughout HIR lowering, name resolution, path lowering, completions, diagnostics, and type-system debug output. `mod_path.rs` builds path segments from `Name`. Edition-aware display is important for user-facing features because a symbol may need raw escaping in one edition but not another.

## Risks

The hygiene field is currently `()`, so macro-introduced identifiers with identical text compare equal even when future hygiene might distinguish them. Missing names intentionally do not have true gensym semantics yet. `as_str` is not edition-safe for user output, so callers should prefer `display`. Parsing field indexes falls back to zero on parse failure, which is robust but can hide malformed source details.

## Test/Build Signals

Useful signals are name-resolution tests, completion/display tests across editions, tuple-field lowering tests, and macro hygiene tests. Build errors may arise if AST name shapes or interned symbol APIs change.

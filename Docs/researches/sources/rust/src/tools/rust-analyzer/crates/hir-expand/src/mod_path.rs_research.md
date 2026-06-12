# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/mod_path.rs

## Purpose

This file lowers Rust module-style paths into a compact `ModPath` representation. It is aimed at use paths and macro/name-resolution paths without angle-bracketed type segments, including special handling for `self`, `super`, `crate`, absolute paths, `$crate`, and `local_inner_macros`.

## Important APIs/Data Structures

- `ModPath` stores a `PathKind` plus a small vector of `Name` segments.
- `PathKind` distinguishes plain, `self`/`super` depth, `crate`, absolute, and resolved `$crate` paths.
- `ModPath::from_src` converts an `ast::Path` using a span-to-syntax-context callback.
- `ModPath::from_tt` converts token-tree views for macro-generated paths.
- `ModPath::from_tokens` converts token streams already separated into path segments.
- Accessors and helpers include `segments`, `push_segment`, `pop_segment`, `len`, `textual_len`, `is_ident`, `is_self`, `is_Self`, `as_ident`, `display`, and `display_verbatim`.
- `resolve_crate_root` resolves `$crate` by walking syntax-context marks and returning the defining crate.
- The exported `path!` and `tool_path!` macros construct known absolute or rust-analyzer tool paths.

## Control Flow

`convert_path` inspects the first AST path segment to establish `PathKind`, then appends remaining name segments. It rejects type-qualified path segments because they are not valid for the intended import/path lowering use case. For `$crate`, it resolves the crate from hygiene context and falls back to `crate` when no macro context is available. After normal conversion, it checks for the `local_inner_macros` case: a single plain macro call path inside a macro expansion whose definition requested local-inner semantics is rewritten to `$crate` or `crate`.

`convert_path_tt` performs similar work over token-tree leaves. It recognizes leading `::`, `$crate`, `self`, chains of `super`, `crate`, and normal idents, then gathers later ident leaves as segments. `resolve_crate_root` normalizes macro-rules contexts, then searches reversed marks for opaque and semi-opaque expansion marks to find the macro definition crate.

## Dependencies

The file depends on `hir_expand::db::ExpandDatabase`, hygiene `Transparency`, `Name`, token-tree types, `base_db::Crate`, interned symbols, parser token kinds, `span::SyntaxContext`, and `syntax::ast`. It also uses `smallvec` for cheap one-segment paths.

## Integration Points

`ModPath` is interned by the crate root and is consumed by name resolution, import lowering, macro resolution, and path display. `resolve_crate_root` links path lowering to macro hygiene and `MacroCallId` lookup. The `path!` macro enforces registration of known core/std paths through `__known_path!`, which makes new hard-coded paths visible in review.

## Risks

The `$crate` and `local_inner_macros` logic is intentionally approximate and comments call out unstable macro-definition configurations where it may be wrong. `from_tt` filters out subtrees and accepts only simple ident/punctuation paths, so callers must not use it for generic or type-qualified paths. `PathKind::Super` uses `u8`, so extremely deep `super` chains are not represented beyond that capacity. Display with `display_verbatim` bypasses edition-aware raw identifier escaping.

## Test/Build Signals

Relevant signals are path-lowering and name-resolution tests, especially around macro-expanded `$crate`, `local_inner_macros`, edition-sensitive display, and imports using `self`, `super`, `crate`, and absolute paths. Build failures often indicate known-path macro registration drift or symbol changes.

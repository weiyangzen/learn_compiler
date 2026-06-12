# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/hover/render.rs

## Purpose

This module is the rendering layer for rust-analyzer hover content in the `ide` crate. It turns already-resolved syntax, HIR definitions, types, literals, lints, keyword docs, memory layout data, const-eval results, and closure capture information into `HoverResult` or `Markup` values suitable for the public hover pipeline in `hover.rs`.

The file does not decide which token or AST node should produce hover information. Instead, its public `pub(super)` functions are called by the surrounding hover dispatcher after semantic classification has happened. The output is mostly fenced Markdown/Rust/text blocks plus optional `HoverAction::GoToType` actions.

## Important APIs and Data Structures

- `type_info_of`, `closure_expr`, `try_expr`, `deref_expr`, `underscore`, `struct_rest_pat`, `try_for_lint`, `definition`, `literal`, `process_markup`, and `path` are the main module-visible entry points consumed by `hover.rs`.
- `HoverResult` carries `markup: Markup` and `actions: Vec<HoverAction>`. This renderer usually starts with `HoverResult::default()`, fills markup, then appends goto-type actions when target definitions are discovered.
- `HoverConfig` controls documentation, keyword hovers, link rewriting, memory-layout rendering, truncation limits for displayed ADTs/traits/substitutions, and drop-glue display.
- `MemoryLayoutHoverConfig` and `MemoryLayoutHoverRenderKind` drive `render_memory_layout`, including decimal, hexadecimal, or combined output for size, alignment, offset, padding, and niche count.
- `Definition` is the central resolved IDE definition enum. `definition` pattern-matches it to render labels, docs, const/static values, memory layout, drop glue, trait dyn compatibility, variance, and module paths.
- `TypeInfo { original, adjusted }` is rendered by `type_info` and special-cased by `closure_ty`. Adjusted types are shown as coercions.
- `KeywordHint` is a small local struct containing a rendered keyword description, the standard-library keyword module name, and any hover actions discovered from expression typing.
- `DropInfo` is a local helper that separates a type's maximum field drop-glue requirement from whether the container itself has a destructor.

## Control Flow

Type hovers start in `type_info_of`, `closure_expr`, `underscore`, `deref_expr`, or `try_expr`. These functions query `Semantics` for expression, pattern, or type inference results, then delegate to `type_info` or produce a custom text block. Most type paths collect target `hir::ModuleDef`s through `walk_and_push_ty`; if any navigable targets are found, `HoverAction::goto_type_from_targets` creates a `GoToType` action.

`type_info` first gives closures to `closure_ty`. Non-closure types render either a single Rust fenced block or a text block showing both `Type:` and `Coerced to:` when `TypeInfo.adjusted` is present. It appends notable trait information when `notable_traits` returns matches.

`closure_ty` renders the closure's `impl Fn*` style signature, optional memory layout, any coercion target, and a captures section. Each capture is described by source place and `CaptureKind`; empty capture sets produce a fixed "captures nothing" message. It also includes the closure's inferred `Fn` trait as a goto-type target when available.

`try_expr` walks syntax ancestors until it finds the enclosing function, closure, or async/try/const block that determines the propagation target type. It suppresses unhelpful `Option`-to-`Option` hovers, narrows `Result<T, E>` comparisons to the error type pair, and renders a padded text table showing the type propagated by `?`.

`definition` is the broadest renderer. It builds a label using limited displays for traits, structs, unions, enums, enum variants, macros, functions, or generic `def.label`. It then conditionally computes documentation, const/static/enum discriminant values, memory layout, drop glue, notable traits, variance, dyn compatibility, module path, and generic substitution text. The final assembly is delegated to `markup`.

`literal` casts the token's parent to an `ast::Literal`, determines whether it is in a pattern or expression, obtains the inferred type, and formats decoded literal value details. Numeric hovers include alternate bit/base representations; string-like hovers protect embedded backticks and truncate at the first newline.

`keyword` validates configuration and token kind, resolves a standard-library keyword module with `FamousDefs` and `find_std_module`, uses `keyword_hints` for the heading and actions, then calls `process_markup` so doc links are either rewritten or stripped.

`try_for_lint` handles attribute-call tokens for `feature`, built-in lint attributes, and `clippy::` lint names. It binary-searches generated lint tables and renders the lint label plus description.

`render_memory_layout`, `render_dyn_compatibility`, `definition_path`, `definition_owner_name`, `path`, and `markup` are formatting helpers. `markup` also shifts documentation range maps by the size of the generated prefix so rewritten links remain aligned.

## Dependencies

- HIR APIs provide semantic data: `Semantics`, `Definition`-adjacent HIR types, `Type`, `TypeInfo`, `Trait`, `Layout`, `DropGlue`, display helpers, dyn-compatibility diagnostics, source access, and crate/module information.
- `ide_db` supplies `RootDatabase`, definition wrappers, documentation/range-map support, standard-library lookup through `FamousDefs` and `find_std_module`, generated lint/feature tables, and macro-expansion prettification.
- `syntax` supplies AST node/token casts, syntax traversal, token kinds, `match_ast!`, sibling navigation, and text positions.
- `crate::hover` supplies `SubstTyLen`, `notable_traits`, and `walk_and_push_ty`; `crate::doc_links` supplies link removal/rewriting; `crate::interpret` renders const-eval errors.
- External crates include `either` for dual doc/input variants, `itertools` for joins and formatted iteration, `rustc_apfloat` for f16/f128 literal parsing, and `stdx::format_to` for efficient string assembly.

## Integration Points

- `hover.rs` declares `mod render;` and calls these functions from the hover offset/ranged dispatch paths after token and definition classification.
- `HoverAction::goto_type_from_targets` in `hover.rs` depends on this module's `path` helper to produce displayable module paths for goto-type hover actions.
- Documentation rendering integrates with `doc_links::{rewrite_links, remove_links}` through `process_markup`; callers pass the current `Definition` so intra-doc links can resolve against the right owner.
- Standard keyword hovers integrate with the Rust standard-library documentation model by mapping keywords to modules such as `*_keyword`, `prim_fn`, and `self_upper_keyword`.
- Memory-layout and drop-glue output is controlled by `HoverConfig` fields defined in `hover.rs`, so clients can turn these expensive or verbose extras on and off.
- Const/static rendering integrates with HIR const evaluation and macro expansion; with `RA_DEV` set, failed evaluations include rendered const-eval errors in addition to source/body fallback text.

## Risks

- Many paths silently return `None` when semantic data, source data, docs, layout, or crate context is unavailable. This is appropriate for hover fallback behavior but can hide regressions unless covered by targeted hover tests.
- The renderer hand-builds Markdown and fenced blocks. Incorrect escaping, padding, or delimiter choices can break hover formatting, especially for literal values containing backticks, newlines, or only spaces.
- `definition` mixes many concerns: labels, docs, values, layout, drop info, variance, dyn compatibility, notable traits, and substitutions. Adding new `Definition` variants or HIR display behavior can easily leave hover output incomplete or inconsistent.
- Memory-layout rendering calls layout queries and then unconditionally pops a trailing space and comma from `label`. It relies on at least one configured/rendered field producing output whenever `config` is present; an empty enabled config or all unavailable optional fields would be fragile.
- Const/static value rendering may evaluate code or fall back to source extraction and macro prettification. Error handling changes in HIR const eval, macro span maps, or `RA_DEV` behavior can alter user-visible hover text.
- Keyword and lint hovers rely on generated lint tables and standard-library module naming conventions. Changes to generated table sort order or keyword module names would break lookup.
- The power-of-two exponent helper intentionally panics if passed a non-power-of-two. Current callers guard this, and tests cover representative values, but new callers must preserve the precondition.

## Test and Build Signals

- The file contains unit tests for `is_pwr2minus1`, `is_pwr2plus1`, and `pwr2_to_exponent`, covering zero, small powers, near powers, and `u128::MAX` edge cases.
- Broader hover behavior is expected to be tested through the `ide/src/hover.rs` test module and rust-analyzer hover fixtures, since most functions here require a populated `RootDatabase` and HIR semantic context.
- The enclosing crate is `sources/rust/src/tools/rust-analyzer/crates/ide` with package name `ide`; its `Cargo.toml` lists the local dependencies used by this file (`hir`, `ide-db`, `syntax`, `span`, `stdx`) plus external formatting/parsing helpers (`either`, `itertools`, `rustc_apfloat`).
- A focused build/test signal for this file would be running the `ide` crate tests from the rust-analyzer workspace, especially tests matching hover plus the local unit tests in `hover::render`.

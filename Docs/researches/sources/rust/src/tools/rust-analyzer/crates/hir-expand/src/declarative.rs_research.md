# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/declarative.rs

## Purpose
This file builds and runs compiled declarative macro expanders for `macro_rules!` and macros 2.0. It converts macro definitions from syntax to MBE declarations, records their hygiene transparency and edition, and exposes hygienic and unhygienic expansion entry points.

## Important APIs/Data Structures
- `DeclarativeMacroExpander` stores an `mbe::DeclarativeMacro`, its `Transparency`, and the edition to use when applying hygiene marks.
- `expand` runs a declarative macro with hygiene marking and returns both the expanded token tree and optional matched arm index.
- `expand_unhygienic` runs expansion without applying marks, used for speculative or fallback behavior.
- `DeclarativeMacroExpander::expander` is a tracked query that parses a macro definition AST into a compiled MBE expander.
- The local `transparency` closure reads `#[rustc_macro_transparency = "..."]` via expanded attributes.
- The local `ctx_edition` closure determines the edition from a syntax context or defining crate.

## Control Flow
When an expander is requested, the file parses the defining `HirFileId`, finds the macro AST node, and branches between `macro_rules!` and `macro`. For `macro_rules!`, it tokenizes the token tree using MBE doc-comment mode and calls `mbe::DeclarativeMacro::parse_macro_rules`. For macros 2.0, it tokenizes optional args and body and calls `parse_macro2`. It also scans attributes for an explicit transparency setting, defaulting to semi-opaque for `macro_rules!` and opaque for macros 2.0. During expansion, a definition parse error produces a macro-definition expansion error; otherwise the MBE expander receives a callback that applies hygiene marks using the recorded transparency.

## Dependencies
The module depends on `mbe`, `base_db::Crate`, span editions and syntax contexts, local `ExpandDatabase`, `AstId`, macro call style/ID types, `attrs::{expand_cfg_attr, AstKeyValueMetaExt, AstPathExt}`, `hygiene::{Transparency, apply_mark}`, `syntax_bridge`, and `DocCommentDesugarMode::Mbe`.

## Integration Points
`db.rs` calls `decl_macro_expander` for declarative macro definitions and dispatches expansion through `DeclarativeMacroExpander::expand`. `expand_speculative` uses `expand_unhygienic` for speculative declarative expansion. Hygiene handling integrates with `hygiene.rs`, and transparency attributes are interpreted through the attribute utilities in `attrs.rs`.

## Risks
Transparency and edition handling are subtle. Incorrect defaults or attribute parsing can change name resolution across macro boundaries. The `ctx_edition` closure unwraps outer expansion for non-root contexts, relying on the invariant that only root contexts lack an outer expansion. Definition parse errors are stored in the MBE expander, so callers must check `mac.err()` before expanding. Differences between `macro_rules!` and macros 2.0 tokenization must stay aligned with `syntax_bridge` and MBE parser expectations.

## Test/Build Signals
There are no local tests. Important signals are declarative macro expansion tests, hygiene tests involving transparent/semiopaque/opaque macros, macro 2.0 tests, and edition-specific macro behavior. Compile-time checks catch API drift in `mbe` and syntax_bridge.

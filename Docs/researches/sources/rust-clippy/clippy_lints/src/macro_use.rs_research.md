# Research: sources/rust-clippy/clippy_lints/src/macro_use.rs

## Purpose
Implements `MACRO_USE_IMPORTS`, a pedantic lint that suggests replacing Rust 2018 `#[macro_use] use ...` imports with direct macro imports.

## Important APIs/Data Structures
`MacroUseImports` stores `imports` from `#[macro_use]` module imports, a `collected` span set to avoid duplicate macro references, and `mac_refs` containing observed macro names. `MacroRefData` currently stores only a macro name.

## Control Flow
`check_item` records remote module macro exports from `#[macro_use] use` items on Rust 2018 or later. The same pass also collects macro references from expanded items. `check_expr`, `check_stmt`, `check_pat`, and `check_ty` gather expanded macro call sites, using slightly different name extraction for expression/statement versus pattern/type contexts. At `check_crate_post`, recorded imports are matched against observed macro references, grouped by import root and item owner, and emitted as suggestions to remove the attribute and add `use root::{macros...};`.

## Dependencies
Depends on Rust HIR item/expr/pat/type callbacks, module children lookup, diagnostic names and `DefKind::Macro`, edition checks, `FxHashSet`, and `BTreeMap`.

## Integration Points
Runs as a late lint pass and relies on all HIR callbacks before crate-post aggregation. It integrates with macro expansion spans via `source_callsite` and `source_callee`.

## Risks
Name matching uses suffix/name heuristics and can be blocked by unrelated macro references, causing false negatives. The suggestion is `MaybeIncorrect`, reflecting path grouping and ambiguity risks.

## Test/Build Signals
Tests should cover Rust 2018 gating, grouped imports, duplicate macro names, macro invocations in expressions/patterns/types/items, and expanded imports that should suppress suggestions. No local test harness is present in the file.

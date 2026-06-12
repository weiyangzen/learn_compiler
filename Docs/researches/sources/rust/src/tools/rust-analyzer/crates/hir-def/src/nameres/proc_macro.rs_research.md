# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/proc_macro.rs

## Purpose

This file contains nameres-specific procedural macro declarations and parsing helpers. It converts attributes on functions into procedural macro declarations and parses derive macro metadata, including derive helper attributes.

## Important APIs and data structures

- `ProcMacroDef` stores the exported macro `Name` and `ProcMacroKind`.
- `ProcMacroKind` has `Derive { helpers }`, `Bang`, and `Attr` variants.
- `ProcMacroKind::to_basedb_kind` maps hir-def macro kinds into `hir_expand::proc_macro::ProcMacroKind`.
- `Attrs::parse_proc_macro_decl` detects `#[proc_macro]`, `#[proc_macro_attribute]`, and `#[proc_macro_derive(...)]`.
- `Attrs::parse_proc_macro_derive` extracts the derive declaration token tree.
- `parse_macro_name_and_helper_attrs` parses the token-tree shape shared by `#[proc_macro_derive]` and `#[rustc_builtin_macro]`.

## Control flow

`parse_proc_macro_decl` checks attribute categories in priority order: bang proc macro, attribute proc macro, then custom derive. For derives, it delegates to `parse_proc_macro_derive`; if parsing fails but the derive attribute exists, it still returns a derive macro using the function name and no helpers, preserving a usable declaration in malformed code.

`parse_macro_name_and_helper_attrs` accepts either a single ident (`Trait`) or the four-element form `Trait, attributes(...)`. Helper names are collected only from ident leaves inside the helper subtree; non-ident tokens are ignored rather than causing the whole parse to fail.

## Dependencies

The implementation uses `hir_expand::name::{Name, AsName}`, interned symbols from `intern::sym`, token-tree types from `crate::tt`, and `crate::item_tree::Attrs`. It uses `itertools::Itertools::collect_array` to match exact token-tree lengths.

## Integration points

Name resolution uses these helpers while collecting proc macro crates and exported derives. Macro resolution tests in `nameres/tests/macros.rs` validate proc macro collection, helper attributes, and macro subnamespace selection. The base-db kind mapping connects this hir-def representation to macro expansion infrastructure in `hir-expand`.

## Risks

The parser is intentionally shape-based and minimal. Attribute syntax that differs from the expected token tree will fall back to a derive declaration without helpers, which preserves resilience but can hide malformed helper metadata. Helper collection silently skips non-ident tokens, so diagnostics must come from another layer if strict validation is required.

## Test/build signals

The strongest signals are the proc macro tests in `nameres/tests/macros.rs`: `resolves_proc_macros`, `proc_macro_censoring`, `collects_derive_helpers`, `resolves_derive_helper`, `macro_sub_namespace`, and builtin derive tests. The `hir-def` test suite should catch regressions in exported macro names and helper attributes.

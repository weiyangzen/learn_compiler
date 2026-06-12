# Research: sources/rust/compiler/rustc_attr_parsing/Cargo.toml

## Purpose
This manifest defines the internal `rustc_attr_parsing` crate. The crate parses Rust attributes into structured HIR attribute kinds and diagnostics.

## Important APIs and Data Structures
The manifest declares package name `rustc_attr_parsing`, version `0.0.0`, and edition `2024`. Its dependency set includes rustc internal crates for ABI, AST, pretty printing, diagnostics, feature gates, HIR attributes, lexer/parser support, sessions, spans, targets, and lint definitions, plus `thin-vec`.

## Control Flow
Cargo uses this file to resolve the local rustc workspace dependencies. There is no runtime control flow in the manifest, but dependency ordering is bounded by tidy alphabetical markers.

## Dependencies
Local dependencies are `rustc_abi`, `rustc_ast`, `rustc_ast_pretty`, `rustc_data_structures`, `rustc_errors`, `rustc_feature`, `rustc_hir`, `rustc_lexer`, `rustc_lint_defs`, `rustc_macros`, `rustc_parse`, `rustc_parse_format`, `rustc_session`, `rustc_span`, and `rustc_target`. External dependency is `thin-vec = "0.2.15"`.

## Integration Points
This crate sits between parser-facing AST/meta-item structures and later compiler consumers of `rustc_hir::attrs::AttributeKind`. Attribute parser modules listed in this work item rely on these dependencies for target validation, feature gating, lint emission, and structured output.

## Risks
Dependency changes can affect compile times and layering. The tidy markers imply dependency ordering may be checked by repository tooling. Because this is an internal compiler crate, local path dependency API drift is the main compatibility risk.

## Test/Build Signals
Build validation is `cargo`/bootstrap compilation of `rustc_attr_parsing` as part of the compiler workspace. Tidy should confirm dependency ordering remains alphabetical inside the marked block.

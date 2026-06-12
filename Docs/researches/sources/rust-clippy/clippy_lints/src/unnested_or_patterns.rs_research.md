# Research: sources/rust-clippy/clippy_lints/src/unnested_or_patterns.rs

## Purpose
Defines `UNNESTED_OR_PATTERNS`, rewriting repeated constructor alternatives like `Some(0) | Some(1)` into nested or-patterns.

## Important APIs/Data Structures
`UnnestedOrPatterns` stores MSRV state. Transformation helpers include `remove_all_parens`, `insert_necessary_parens`, `unnest_or_patterns`, `transform_with_focus_on_idx`, `extend_with_struct_pat`, and related extraction utilities.

## Control Flow
Early pass hooks inspect match arms, let expressions, params, and locals when or-pattern MSRV is met. The lint clones the AST pattern, normalizes parens, transforms matching alternatives bottom-up, reinserts required parens, and suggests the pretty-printed pattern.

## Dependencies
Uses rustc AST mut visitors, pattern equality helpers from `clippy_utils::ast_utils`, MSRV stack, pretty printer, `ThinVec`, and early diagnostics.

## Integration Points
Runs as an `EarlyLintPass` because it rewrites AST patterns before HIR lowering.

## Risks
Pattern transformation must preserve binding identity, mutability, rest patterns, field order, and precedence. Pretty-print suggestions can differ stylistically from original source.

## Test/Build Signals
Test tuple/tuple-struct/slice/struct/ref/box/binding patterns, nested ors, rest patterns, shorthand fields, guards/macros skipped, parenthesization, MSRV below support, and machine-applicable suggestions.

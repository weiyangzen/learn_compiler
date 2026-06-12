# Research: sources/rust/src/tools/clippy/clippy_lints/src/len_zero.rs

## Purpose
This file implements `LEN_ZERO` and `COMPARISON_TO_EMPTY`, style lints that replace `.len()` comparisons or direct comparisons with empty strings/slices by `.is_empty()` when that method is available and MSRV-compatible.

## Important APIs/Data Structures
The main pass is `LenZero`, configured by MSRV. It analyzes `ExprKind::Let`, `ExprKind::MethodCall`, and binary comparison expressions. Helper routines identify empty string/array literals, strip enclosing parentheses from spans, and determine whether a receiver type has a stable `is_empty` method through inherent impls, trait objects, projections, deref targets, arrays, slices, and strings.

## Control Flow
`check_expr` first handles `if let` comparisons against empty slice/string patterns. It then handles explicit `PartialEq` method calls and binary comparisons such as `len() == 0`, `0 < len()`, and `len() >= 1`, normalizing them into `is_empty` or `!is_empty` suggestions. `check_cmp` distinguishes `.len()` calls from direct empty literal comparisons. `has_is_empty` recursively checks receiver types and stability before any suggestion is emitted.

## Dependencies
Dependencies include rustc HIR expressions/patterns/literals, type and stability queries, MSRV utilities, deref trait lookup, Clippy suggestion builders, and source snippet helpers.

## Integration Points
`lib.rs` registers `LenZero::new(conf)` as a late pass. The lint relies on the ecosystem convention enforced by `len_without_is_empty.rs`, but it independently checks that `is_empty` exists and is stable for the receiver.

## Risks
Suggestion correctness depends on span recovery, operator polarity, and preserving parentheses. Stability/MSRV checks are subtle for unstable features and deref chains. The pass intentionally skips cases where `is_empty` is unavailable or where the expression is inside an `is_empty` implementation.

## Test/Build Signals
Tests should cover all comparison operators, reversed operands, empty strings/arrays, `if let` patterns, trait objects, projections, deref-derived `is_empty`, MSRV/stability gating, parenthesized expressions, and macro expansion suppression. Build signals are successful type/stability queries and machine-applicable suggestion generation.

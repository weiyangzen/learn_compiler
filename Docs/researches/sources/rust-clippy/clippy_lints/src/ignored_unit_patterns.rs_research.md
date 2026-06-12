# Research: sources/rust-clippy/clippy_lints/src/ignored_unit_patterns.rs

## Purpose

`ignored_unit_patterns.rs` suggests replacing wildcard patterns of type `()` with explicit `()` patterns.

## Important APIs/Data Structures

The pass is `IgnoredUnitPatterns`. It uses HIR pattern nodes, parent HIR nodes, typed pattern types, and emits `IGNORED_UNIT_PATTERNS` suggestions.

## Control Flow

`check_pat` matches wildcard patterns outside expansions whose type, after peeling references, is unit. It skips function parameters at item level and `let` statements with explicit type annotations, then suggests replacing `_` with `()`.

## Dependencies

Dependencies include late lint context, HIR `PatKind`, parent-node inspection, type checking for pattern types, and Clippy diagnostics.

## Integration Points

The lint integrates as a standalone pedantic pattern lint and works at every pattern visited by the late lint pass.

## Risks

False positives are avoided for function signatures and explicitly typed lets, where `_` can be intentional API or annotation style. It does not rewrite larger patterns beyond the wildcard span.

## Test/Build Signals

Tests should cover match arms, `if let`, `let` without and with explicit type, function parameters, references to unit, macro expansions, and nested unit patterns.

# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_range_patterns.rs

## Purpose
Rewrites OR patterns made from consecutive integer literals or ranges into a single inclusive/exclusive range pattern.

## Important APIs/Data Structures
`MANUAL_RANGE_PATTERNS` is implemented by `ManualRangePatterns`. `Num` stores an `i128` value and source span. `expr_as_i128` parses pattern literals, including negated integer literals, while preserving the known limitation for large `u128` values.

## Control Flow
`check_pat` targets `PatKind::Or` with at least three alternatives, or multiple alternatives including ranges. It collects literal values and existing ranges, computes the min and max, then walks every integer in the span to prove all values are covered by either a literal or one of the ranges. If coverage is contiguous, it suggests `min..=max` or the appropriate range-end spelling.

## Dependencies
Uses HIR pattern expressions, Rust literal kinds, `FxHashSet`, `SpanRangeExt` source text extraction, lint context macro-span checks, and Clippy diagnostics.

## Integration Points
This is a pattern lint in the late lint pass. It runs wherever patterns are checked and emits a machine-applicable suggestion only when min/max source text is recoverable.

## Risks
Large unsigned literals are intentionally unsupported because signed handling uses `i128`. Exhaustively walking `min..=max` is simple but could be expensive for very wide ranges, though only after parsing explicit pattern alternatives.

## Test/Build Signals
Tests should include unordered literals, negative literals, overlapping ranges, exclusive ranges, gaps that should not lint, macro patterns, large `u128` non-lints, and source-text recovery.

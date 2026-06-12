# Research: sources/rust-clippy/clippy_lints/src/manual_range_patterns.rs

## Purpose
Implements `MANUAL_RANGE_PATTERNS`, replacing contiguous OR patterns like `1 | 2 | 3` with range patterns.

## Important APIs/Data Structures
`Num` stores an `i128` value and source span. `expr_as_i128` converts literal pattern expressions, including negated literals. The pass uses `FxHashSet` for individual numbers and a vector of inclusive ranges.

## Control Flow
`check_pat` targets OR patterns with at least three alternatives or multiple alternatives including a range, ignoring external macros. It parses each alternative as a literal or bounded range, tracks min/max, normalizes exclusive range ends, and verifies every value between min and max is covered by numbers or ranges. If contiguous, it suggests `min..=max` or preserves the max range end kind.

## Dependencies
Uses HIR pattern expressions, literal parsing, `RangeEnd`, source text extraction, and lint context macro checks.

## Integration Points
Standalone late lint over patterns. It can run wherever HIR patterns are visited, including match arms and `matches!`.

## Risks
`u128` values above `i128::MAX` are intentionally unsupported. The coverage loop is straightforward but could be costly only for very large numeric spans; source patterns normally keep this bounded.

## Test/Build Signals
Tests should cover literals, ranges, overlaps, gaps, exclusive ends, negative values, external macro suppression, and very large unsigned literals.

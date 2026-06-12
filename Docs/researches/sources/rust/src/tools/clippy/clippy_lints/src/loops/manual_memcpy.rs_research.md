# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/manual_memcpy.rs

## Purpose
This file detects range-based loops that manually copy or clone elements from one slice-like collection to another and suggests `copy_from_slice` or `clone_from_slice`.

## Important APIs/Data Structures
The main API is `check(cx, pat, arg, body, expr) -> bool`. Internal structures include `Start`, `StartKind`, `IndexExpr`, `Offset`, `OffsetSign`, and `MinifyingSugg`, which model the range index, auxiliary counters, and index offsets used to build slice ranges.

## Control Flow
The check matches `for i in start..end` with a binding pattern. It collects the range variable plus additional loop counters initialized before the loop and incremented once per iteration. It accepts only assignment statements, ignoring whitelisted counter increments. Each assignment must have indexed destination and source expressions over slice-like bases, with indices derived from known starts plus optional offsets. The source and destination bases must differ and must not directly use the canonical range variable. If all assignments match, it emits one or more replacement calls.

## Dependencies
It depends on `higher::Range`, shared `IncrementVisitor` and `InitializeVisitor`, slice/array/Vec type inspection, `is_copy`, snippet/Sugg utilities, local-use analysis, and enclosing-block discovery.

## Integration Points
`Loops::check_for_loop` runs `manual_memcpy::check` first. When it returns true, `manual_slice_fill`, `needless_range_loop`, and `explicit_counter_loop` are skipped to avoid overlapping diagnostics.

## Risks
The file performs complex syntactic arithmetic on index expressions. Unsupported index forms become false negatives, while alias detection is limited to simple local identity. Suggestions have `Unspecified` applicability because equivalence can depend on borrowing, aliasing, and slice bounds.

## Test/Build Signals
Tests should cover offsets, closed and half-open ranges, arrays with full-length ranges, extra counters, `clone()` on RHS, `Copy` vs non-`Copy` elements, same source/destination rejection, and bodies containing extra statements.

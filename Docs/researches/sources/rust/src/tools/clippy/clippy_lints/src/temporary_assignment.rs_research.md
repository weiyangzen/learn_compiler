# Research: sources/rust/src/tools/clippy/clippy_lints/src/temporary_assignment.rs

## Purpose

Implements the complexity `TEMPORARY_ASSIGNMENT` lint, warning when code assigns into a field or index of a temporary tuple or struct.

## Important APIs/Data Structures

The pass uses a small `is_temporary` helper that recognizes `ExprKind::Struct` and `ExprKind::Tup`. It also uses `is_adjusted` to avoid linting cases where type adjustments make the base expression nontrivial.

## Control Flow

`check_expr` matches assignments, peels field and index projections from the assignment target to find the base expression, and emits a simple diagnostic when the base is a temporary struct or tuple and is not adjusted.

## Dependencies

Depends on HIR assignment, field, index, struct, and tuple expression kinds, Clippy adjustment detection, and diagnostics.

## Integration Points

Runs as a late lint because adjustment information is available. It integrates with readability checks around code that constructs a value only to immediately mutate part of it.

## Risks

The lint is intentionally simple and may miss other temporary-producing expressions. It does not suggest a rewrite because the desired full initializer depends on the specific aggregate.

## Test/Build Signals

Tests should cover tuple field assignment, struct field assignment, indexed temporary assignment, adjusted expressions, non-temporary bases, and macro behavior.

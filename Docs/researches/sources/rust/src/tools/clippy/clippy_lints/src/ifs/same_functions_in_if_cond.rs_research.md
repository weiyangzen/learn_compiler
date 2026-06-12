# Research: sources/rust/src/tools/clippy/clippy_lints/src/ifs/same_functions_in_if_cond.rs

## Purpose
This file implements `SAME_FUNCTIONS_IN_IF_CONDITION`, reporting repeated conditions that are not value-identical but are structurally identical enough to indicate repeated function calls in an if-chain condition.

## Important APIs/Data Structures
`check` uses `search_same` with `hash_expr`. Its equality closure rejects macro-expanded expressions and rejects conditions already equal under `eq_expr_value`, then uses `SpanlessEq::eq_expr` to catch repeated call structure.

## Control Flow
The checker groups same-hash conditions that pass the equality predicate and emits a diagnostic over all matching condition spans. It intentionally avoids duplicating `IFS_SAME_COND` output by returning false when value equality already holds.

## Dependencies
The file depends on expression hashing, spanless equality, value equality, root syntax context, and Clippy diagnostics.

## Integration Points
`ifs/mod.rs` invokes this immediately after `ifs_same_cond`, so it catches repeated call-shape patterns after the stricter no-side-effects condition lint has run.

## Risks
This lint deliberately warns even though repeated function calls may be intentional or side-effectful. Macro-expanded expressions are skipped to avoid noisy generated-code reports.

## Test/Build Signals
Tests should include repeated function calls with different compared values, exact repeated conditions suppressed in favor of `IFS_SAME_COND`, macro-generated conditions, and multi-branch groups.

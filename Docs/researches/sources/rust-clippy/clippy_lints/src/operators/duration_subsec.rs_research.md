# Research: sources/rust-clippy/clippy_lints/src/operators/duration_subsec.rs

## Purpose
Replaces manual division of `Duration::subsec_nanos` or `subsec_micros` with more direct subsecond accessor methods.

## Important APIs/Data Structures
`check` recognizes `Div` operations where the left side is a `Duration` method call and the right side is a constant divisor.

## Control Flow
The lint matches `subsec_micros() / 1_000`, `subsec_nanos() / 1_000`, and `subsec_nanos() / 1_000_000`, then suggests `subsec_millis` or `subsec_micros` on the same receiver.

## Dependencies
Uses `ConstEvalCtxt::eval_local`, diagnostic items for `Duration`, `MaybeDef`, symbols, snippets, and `span_lint_and_sugg`.

## Integration Points
Called from `operators/mod.rs` on binary expressions and emits `DURATION_SUBSEC`.

## Risks
Only no-argument method calls are handled. Constant evaluation and receiver snippets must preserve context for machine-applicable fixes.

## Test/Build Signals
Tests should include all supported divisor/method pairs, unsupported divisors, borrowed receivers, non-Duration receivers, and expansion-span behavior.

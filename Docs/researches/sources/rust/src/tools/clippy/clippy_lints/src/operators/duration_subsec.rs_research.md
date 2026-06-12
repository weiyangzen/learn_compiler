# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/duration_subsec.rs

## Purpose

Detects manual division of `Duration::subsec_nanos()` or `subsec_micros()` into coarser subsecond units and suggests the direct method.

## Important APIs/Data Structures

`check` recognizes division expressions. It inspects a method call on a `Duration` receiver and a constant divisor, then maps `(subsec_nanos, 1_000)` to `subsec_micros`, `(subsec_nanos, 1_000_000)` and `(subsec_micros, 1_000)` to `subsec_millis`.

## Control Flow

The control flow filters to `/`, confirms the left side is a zero-argument method on `std::time::Duration`, constant-evaluates the right side, selects the direct method name, and emits a replacement over the full expression.

## Dependencies

Uses `ConstEvalCtxt`, diagnostic-item lookup for `Duration`, method-name symbols, snippets with applicability, and the DURATION_SUBSEC lint.

## Integration Points

Called by `Operators::check_expr` for binary division. It integrates with type checking so similarly named methods on other types are ignored.

## Risks

Only the exact divisors and method names are handled. Source snippet recovery affects suggestion applicability.

## Test/Build Signals

Signals are UI tests for nanos-to-micros, nanos-to-millis, micros-to-millis, non-Duration receivers, nonconstant divisors, and macro contexts.

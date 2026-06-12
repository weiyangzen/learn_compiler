# Research: sources/rust/library/compiler-builtins/libm-test/tests/standalone.rs

## Purpose

Runs explicit case-list tests that include their expected outputs, requiring no external comparison basis.

## Important APIs/Data Structures

`BASIS` is `CheckBasis::None`. `standalone_runner<Op>` iterates `(input, expected)` pairs, calls `Op::ROUTINE` through `TupleCall`, and validates against the explicit expected value. The macro emits one `standalone_<fn>` test for every operation.

## Control Flow

For each routine, the generated test builds a list-mode `CheckCtx`, fetches known-output cases via `case_list::get_test_cases_standalone`, and validates each result. Empty case vectors simply produce no runtime checks for that routine.

## Dependencies

The file depends on `case_list.rs`, `CheckCtx`, `CheckOutput`, `MathOp`, and `TupleCall`. It also relies on `libm_macros::for_each_function!` and `paste` for exhaustive test function emission.

## Integration Points

This suite is the consumer for regression cases with authoritative expected outputs. It is especially useful for values where a basis is unavailable, too slow, or known to disagree with intended behavior.

## Risks

Because explicit outputs are trusted, a wrong literal creates a misleading regression test. Empty generated tests compile and pass, so coverage still depends on case-list content and separate coverage checks.

## Test/Build Signals

Signals are straightforward test failures for explicit expected values, plus compile-time failures if a function lacks matching case-list support or validation support.

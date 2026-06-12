# Research: sources/rust/library/compiler-builtins/libm-test/src/test_traits.rs

## Purpose

Defines generic calling and validation traits that let test harnesses work across many function signatures and return types without per-operation code.

## Important APIs/Data Structures

`TupleCall<Func>` calls a function using a tuple of inputs and offers `call_intercept_panics` to print the input before resuming a panic. `Tuple` exposes tuple element types through `T0`, `T1`, and `T2`; `Unused` fills absent slots. `CheckOutput<Input>` validates an actual result against an expected result. Implementations cover booleans, integer types, floats, and compound return tuples.

## Control Flow

A runner obtains an input tuple, calls the basis and crate functions through `TupleCall`, then calls `validate`. Integer validation consults `SpecialCase::check_int`, handles expected failure/custom/skip actions, and checks equality. Float validation consults `SpecialCase::check_float`, handles NaN policies, sign matching, infinity matching, ULP distance, and stale xfail detection. Tuple output validation validates fields sequentially and enriches errors with full context.

## Dependencies

The file depends on `anyhow`, `libm::support::{DisplayHex, Hex}`, and listed modules `precision.rs`, `run_cfg.rs`, and numeric traits re-exported from `lib.rs`. It is tightly coupled to `MathOp` because `op.rs` requires its tuple/call/check traits as associated-type bounds.

## Integration Points

All comparison suites and standalone tests rely on these traits for the common runner loop. The panic interception path is critical for reproducing failing generated inputs. Error formatting standardizes input, expected, actual, hex, and bit displays across test bases.

## Risks

New function signatures require new `TupleCall` implementations. New output shapes require new `CheckOutput` implementations, especially for functions returning mutable out-parameters as tuples. ULP subtraction assumes signs match first to avoid wraparound, so sign checking order is important.

## Test/Build Signals

Signals are rich `anyhow` error chains printed by test failures, stale expected-failure messages, and compile-time trait-bound errors when an operation signature lacks tuple-call or output validation support.

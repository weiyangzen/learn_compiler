# Research: sources/rust/src/tools/test-float-parse/src/gen_/spot_checks.rs

## Purpose

This module contains hand-picked string inputs for special values and historical float parser regressions. It supplies compact, high-value cases that should run quickly compared with fuzz and exhaustive generators.

## Important APIs and Data Structures

Important data are the `SPECIAL` and `REGRESSIONS` string slices plus `Special` and `RegressionCheck` iterator structs. Both implement `Generator<F>` and use `&'static str` write contexts.

## Control Flow

`Special::new` and `RegressionCheck::new` iterate static slices. `write_string` copies each string into the runner buffer. The validator then parses exact spellings such as mixed-case infinities/NaNs, signed zeros, exponent variants, and very long boundary decimals.

## Dependencies

Dependencies are the shared `Float` and `Generator` traits and standard string writing. The regression strings are self-contained and do not depend on random state.

## Integration Points

It integrates with `register_float` as `special values` and `regression check`. These tests provide fast smoke coverage for known parser edge cases before or alongside huge generators.

## Risks

Risks include trimming or reformatting long string literals, which can destroy the exact regression value. Adding invalid syntax to the static lists would make failures ambiguous between generator intent and parser behavior.

## Test and Build Signals

Signals are selected runs of `special` or `regression`, plus validator failures that include the exact input and decoded float result.

# Research: sources/rust/library/coretests/benches/num/flt2dec/strategy/dragon.rs

## Purpose

Benchmarks the dragon float-to-decimal strategy directly on decoded finite floating-point values.

## Important APIs and Data Structures

Important APIs are `format_shortest`, `format_exact`, `MaybeUninit` digit buffers, `MAX_SIG_DIGITS`, and the parent `decode_finite` helper.

## Control Flow

Each benchmark decodes either `3.141592f64` or `f64::MAX`, prepares an uninitialized digit buffer of length `MAX_SIG_DIGITS`, 3, 12, or 1024, and calls the dragon formatting function inside `Bencher::iter`.

## Dependencies

Depends on `core::num::imp::flt2dec::strategy::dragon::*`, `std::mem::MaybeUninit`, and parent flt2dec imports via `super::super::*`.

## Integration Points

Loaded as `flt2dec::strategy::dragon`. It isolates strategy-level costs from the top-level formatting wrapper.

## Risks

Private strategy APIs and buffer contracts are unstable. Exact-format benches use `i16::MIN` as the exponent limit argument, so behavior is tied to current internal semantics.

## Test and Build Signals

Build signal is successful compilation against dragon internals. Runtime signal is benchmark output for shortest and exact formatting with small/big decoded inputs.

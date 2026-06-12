# Research: sources/rust/library/coretests/benches/num/flt2dec/mod.rs

## Purpose

Benchmarks high-level float-to-decimal formatting and provides shared decoded-float helpers for strategy submodules.

## Important APIs and Data Structures

Important APIs are nested `strategy::{dragon, grisu}`, imports from `core::num::imp::flt2dec::{DecodableFloat, Decoded, FullDecoded, MAX_SIG_DIGITS, decode}`, and the helper `decode_finite`.

## Control Flow

`decode_finite` calls `decode` and panics unless the result is finite. The two top-level benchmarks reuse a byte buffer and format `3.1415926f64` or `f64::MAX` through `write!`.

## Dependencies

Depends on core private flt2dec internals, `std::io::Write`, `test::{Bencher, black_box}`, and strategy child modules.

## Integration Points

Included by `num/mod.rs`; child strategy modules import this module's decoded types, constants, and `Bencher` bindings through `super::super::*`.

## Risks

The file depends on private implementation APIs gated by the benchmark crate. Changes to `FullDecoded` or formatting internals can break these benches even if public formatting remains stable.

## Test and Build Signals

Build signal is access to `flt2dec_internals`. Runtime signal is high-level formatting throughput for small and maximal finite `f64` values plus child strategy benchmark discovery.

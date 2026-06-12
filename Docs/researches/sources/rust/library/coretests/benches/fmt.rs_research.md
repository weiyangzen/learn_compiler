# Research: sources/rust/library/coretests/benches/fmt.rs

## Purpose

Benchmarks formatting and writing overhead for `Vec<u8>`, `String`, dynamic writer trait objects, integer decimal formatting, and binary/octal/hex/exponential formatting.

## Important APIs and Data Structures

Important APIs are `std::fmt::{self, Write as FmtWrite}`, `std::io::{self, Write as IoWrite}`, the `write!` and `format!` macros, `Vec`, `String`, and integer types from `u8` through `u128` and signed variants.

## Control Flow

Writer benchmarks repeatedly write the same string either through concrete values or `dyn io::Write`/`dyn fmt::Write`. Numeric benches format min/max values or append several representative signed values to a reusable `String` buffer, clearing it between iterations.

## Dependencies

Depends on standard formatting and I/O traits plus `test::{Bencher, black_box}`. It relies on macro-generated formatting machinery from core/std rather than local helpers.

## Integration Points

Loaded by `benches/lib.rs` as the formatting benchmark module. It gives performance signals for code paths shared by `format!`, `write!`, debug string escaping, and integer formatter implementations.

## Risks

Benchmarks allocate in some cases (`format!`) and reuse buffers in others, so comparisons should not be treated as isolated formatter costs. Dynamic dispatch benches intentionally include trait-object overhead.

## Test and Build Signals

Build signal is successful compilation of all format specifiers and writer trait calls. Runtime signal is benchmark output for concrete versus dynamic writing and per-integer-format workloads.

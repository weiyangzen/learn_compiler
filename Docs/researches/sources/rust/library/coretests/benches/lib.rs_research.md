# Research: sources/rust/library/coretests/benches/lib.rs

## Purpose

Acts as the benchmark crate root for coretests, enabling unstable features and registering benchmark modules.

## Important APIs and Data Structures

Important crate attributes enable `test`, `bench_black_box`, `iter_next_chunk`, `trusted_random_access`, `new_range_api`, `core_private_bignum`, `flt2dec_internals`, `int_roundings`, `bigint_helper_methods`, `ascii_char`, and `slice_as_chunks`. The helper API is `bench_rng`, which returns a deterministic `rand_xorshift::XorShiftRng` seeded from a fixed byte array.

## Control Flow

At compile time, the file imports `test`, declares benchmark modules, and provides the shared RNG helper. There is no benchmark runtime loop here; control passes to each module's `#[bench]` functions.

## Dependencies

Depends on `rand`, `rand_xorshift`, the unstable `test` crate, and sibling modules `any`, `array`, `ascii`, `char`, `fmt`, `hash`, `iter`, `net`, `num`, `ops`, `pattern`, `slice`, `str`, and `tuple`.

## Integration Points

This is the integration point that makes all benchmark submodules part of the coretests benchmark binary. Shared random-data benchmarks call `crate::bench_rng()` for reproducibility.

## Risks

Feature gates are sensitive to compiler evolution. Adding a benchmark that needs another unstable API requires updating this root; changing `bench_rng` changes reproducibility of several numeric and tuple benchmarks.

## Test and Build Signals

Build signal is successful benchmark crate compilation with all feature gates accepted. Runtime signal is discovery of all child `#[bench]` functions by the `test` harness.

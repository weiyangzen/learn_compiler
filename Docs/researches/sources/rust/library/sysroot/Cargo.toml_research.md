# Research: sources/rust/library/sysroot/Cargo.toml

## Purpose
Defines the dummy `sysroot` crate that pulls standard-library crates into the sysroot build graph without producing public documentation.

## Important APIs/data structures
The manifest uses `cargo-features = ["public-dependency"]`, declares `proc_macro`, `std`, and `test` as public path dependencies, and makes `profiler_builtins` optional. Feature entries forward sysroot-level options to `std`, including backtrace, unwind, compiler-builtins, size optimization, profiler, raw dylib, and Enzyme options.

## Control flow
Cargo resolves this crate as a dependency aggregation point. Feature selection on `sysroot` activates corresponding `std` features.

## Dependencies
Depends on adjacent library crates: `../proc_macro`, `../profiler_builtins`, `../std`, and `../test`.

## Integration points
Integrates with bootstrap/sysroot assembly where all required standard crates must appear in one build graph.

## Risks
Feature forwarding drift can make sysroot builds omit required runtime behavior. Public dependency metadata is important for downstream visibility.

## Test/build signals
Build signal is Cargo feature resolution. The crate disables tests, benches, and docs.

# Research: sources/rust/library/unwind/Cargo.toml

## Purpose
Defines the `unwind` crate used by standard-library panic unwinding support.

## Important APIs/data structures
The manifest declares package metadata, disables tests/benches/docs, includes `/libunwind/*`, depends on workspace `core`, conditionally depends on `libc` outside Windows MSVC, and uses `unwinding` for Xous. Features are `llvm-libunwind` and `system-llvm-libunwind`.

## Control flow
Cargo selects dependencies and features based on target cfgs. Lint configuration registers expected custom cfg names for `emscripten_wasm_eh` and `loongarch32`.

## Dependencies
Depends on `rustc-std-workspace-core`, optional platform `libc`, and Xous `unwinding`.

## Integration points
Integrated by `std`/panic runtime builds that need platform-specific unwinder symbols and link directives.

## Risks
Feature combinations must match link logic in `src/lib.rs`; some targets reject `llvm-libunwind`. Incorrect cfgs can cause missing unwind symbols.

## Test/build signals
Cross-target standard-library builds are the main validation signal. The crate itself disables test, bench, and doc generation.

# Research: sources/rust/library/coretests/Cargo.toml

## Purpose

This manifest defines the `coretests` crate, which houses tests and benchmarks for Rust's core library. It disables Cargo's automatic test and bench discovery so the Rust repository can use explicit harness entry points.

## Important APIs and Data Structures

- Package metadata identifies the crate as `coretests`, version `0.0.0`, edition `2024`, and Rust dual license.
- `[lib]` points to `lib.rs` and disables test, bench, and doctest generation for the library target.
- `[[test]]` defines the `coretests` test target at `tests/lib.rs`.
- `[[bench]]` defines the `corebenches` benchmark target at `benches/lib.rs` with `test = true`.
- Development dependencies include `rand` and `rand_xorshift` without default features.
- The unexpected-cfg lint whitelists internal floating-point capability cfgs.

## Control Flow

Cargo reads this manifest to build only the explicitly named test and benchmark targets. The library target is present as support code but is not itself built as a test, benchmark, or doctest target. The benchmark target is routed through the test harness configuration used by Rust's internal benchmark setup.

## Dependencies

The manifest depends on Cargo target semantics and on internal Rust build orchestration. `rand` and `rand_xorshift` support randomized tests or benchmarks while keeping feature sets minimal.

## Integration Points

This crate integrates with the Rust workspace and bootstrap test commands for `library/coretests`. The explicit `tests/lib.rs` and `benches/lib.rs` entry points collect many individual test and benchmark modules, including the two bench files in this work item.

## Risks

Changing `autotests` or `autobenches` can accidentally alter which files Cargo discovers. Moving target paths breaks bootstrap expectations. Updating edition, dependency versions, or lint cfgs can affect a large set of unrelated core tests. The unexpected-cfg whitelist must stay aligned with internal cfgs used by tests.

## Test and Build Signals

The primary signal is successful `library/coretests` build and execution through the Rust build system. Cargo metadata output can confirm target definitions. Bench build success confirms `corebenches` still resolves `benches/lib.rs` and the unstable benchmark harness.

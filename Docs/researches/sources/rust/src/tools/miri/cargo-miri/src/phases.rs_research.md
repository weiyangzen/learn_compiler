# Research: sources/rust/src/tools/miri/cargo-miri/src/phases.rs

## Purpose

`phases.rs` implements the top-level cargo-miri command, rustc wrapper behavior, target runner behavior, and rustdoc rerouting needed for `cargo miri run/test/nextest/setup/clean`.

## Important APIs and Data Structures

Important APIs and data structures are `phase_cargo_miri`, `phase_rustc`, `phase_runner`, `phase_rustdoc`, enums `RustcPhase` and `RunnerPhase`, `CARGO_MIRI_HELP`, `CrateRunInfo`, `CrateRunEnv`, `MiriCommand`, and argument helpers from `util`. It uses JSON files as stand-ins for compiled runnable artifacts.

## Control Flow

`phase_cargo_miri` parses the subcommand, handles help/version, determines targets, runs setup, then invokes Cargo with explicit target, target runner, `RUSTC_WRAPPER`, `RUSTC`, `RUSTDOC`, sysroot, local-crate, and verbosity environment. `phase_rustc` classifies target vs host crates and runnable vs dependency crates; runnable target crates are serialized to JSON instead of compiled, while dependencies are compiled through Miri acting as rustc. `phase_runner` opens that JSON, restores build-time environment, applies `MIRIFLAGS`, and executes Miri. `phase_rustdoc` runs real rustdoc with unstable test-builder/test-runtool wiring so doctests are captured and interpreted.

## Dependencies

It depends on `rustc_version`, standard filesystem/process APIs, serde JSON through utility types, setup helpers, and Cargo/rustdoc/rustc command-line conventions.

## Integration Points

This is the core integration layer between Cargo, rustdoc, Miri, sysroot setup, doctests, nextest, proc-macro skipping, target-specific runner config, and benchmark/test workflows.

## Risks

The main risks are fragile command-line inference, JSON artifact staleness, environment capture surprises, proc-macro test limitations, and mismatches with future Cargo/rustdoc invocation protocols. Some code paths intentionally create fake dep-info files and patch rustc flags, which must stay aligned with Cargo expectations.

## Test and Build Signals

Signals are `cargo miri run`, `cargo miri test`, `cargo miri nextest run`, doctest coverage, `cargo miri clean`, `cargo miri setup --print-sysroot`, and `test-cargo-miri/run-test.py` in CI.

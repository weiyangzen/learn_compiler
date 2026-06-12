# Research: sources/rust/src/tools/miri/cargo-miri/src/main.rs

## Purpose

`main.rs` is the process dispatcher for cargo-miri. It decides whether the current invocation is the top-level `cargo miri`, a rustc wrapper call, a target runner call, a rustdoc call, or a sysroot setup compilation.

## Important APIs and Data Structures

Important APIs are `looks_like_rustdoc`, `main`, modules `arg`, `phases`, `setup`, and `util`, plus phase entry points `phase_cargo_miri`, `phase_rustc`, `phase_runner`, and `phase_rustdoc`. Environment markers include `MIRI_CALLED_FROM_SETUP`, `MIRI_CALLED_FROM_RUSTDOC`, and `RUSTC`.

## Control Flow

`main` skips argv[0], handles setup invocations first, requires a first argument, disambiguates rustdoc recursive calls using `MIRI_CALLED_FROM_RUSTDOC`, then matches the first argument. `miri` enters top-level cargo handling, `runner` enters runner mode, a first argument equal to `RUSTC` enters rustc wrapper build mode, rustdoc-looking arguments enter rustdoc mode, and anything else reports a fatal diagnostic.

## Dependencies

It depends on standard environment/iterator APIs and the local phase/util modules.

## Integration Points

This file is the integration hub for all recursive cargo-miri invocations. It connects Cargo's `RUSTC_WRAPPER`, `RUSTDOC`, and target runner protocols to Miri-specific setup, build capture, and interpretation phases.

## Risks

Phase detection is heuristic for rustdoc and depends on Cargo/rustdoc invocation conventions. Environment variable collisions or unexpected wrappers can route an invocation to the wrong phase, producing confusing failures.

## Test and Build Signals

Signals are the `test-cargo-miri` suite, doctest runs, `cargo miri run/test/setup/clean`, and CI's environment-confusion test path that sets `RUSTC`, `MIRI`, and wrapper config.

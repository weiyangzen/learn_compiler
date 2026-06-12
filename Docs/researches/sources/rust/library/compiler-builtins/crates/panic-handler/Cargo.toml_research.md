# Research: sources/rust/library/compiler-builtins/crates/panic-handler/Cargo.toml

## Purpose

This manifest defines a tiny private helper crate that supplies a panic handler for no_std tests on targets requiring one.

## Important APIs/Data Structures

Important settings are edition 2024, private publishing, and disabled lib test and bench harnesses.

## Control Flow

Cargo builds the crate as a library without test/bench harness injection so it can provide exactly the panic handler symbol needed by dependent no_std tests.

## Dependencies

There are no declared dependencies; the source uses only `core`.

## Integration Points

It integrates with cross-target compiler-builtins tests that need a `#[panic_handler]` without pulling in std.

## Risks

Adding dependencies or enabling harnesses could introduce unwanted symbols or panic behavior on bare-metal targets.

## Test/Build Signals

Build signal is successful compilation for no_std test targets; there is no meaningful runtime test beyond link success.

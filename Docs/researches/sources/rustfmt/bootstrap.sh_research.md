# Research: sources/rustfmt/bootstrap.sh

## Purpose

This script bootstraps rustfmt by building a release binary and using it to format key source and test files.

## Important APIs and Data Structures

Important commands are `cargo build --release`, direct `target/release/rustfmt` invocations on main source files, and a loop over `tests/target/*.rs` that skips files containing `rustfmt-` directives.

## Control Flow

The script builds rustfmt, formats `src/lib.rs`, binary entry points, cargo-fmt entry point, and eligible target tests, then leaves diffs for the developer to inspect.

## Dependencies

It depends on bash, Cargo, the local rustfmt source tree, and the just-built release formatter binary.

## Integration Points

It integrates with formatter self-hosting workflows where rustfmt is used to update its own code and tests.

## Risks

Risks include broad formatting churn, skipping directive-bearing files by simple grep, and using the current local formatter behavior even when it is under development.

## Test and Build Signals

The signal is a successful release build followed by deterministic formatting diffs that can be reviewed.

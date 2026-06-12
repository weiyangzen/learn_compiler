# Research: sources/rustfmt/Makefile.toml

## Purpose

This cargo-make file defines common rustfmt developer tasks and aliases.

## Important APIs and Data Structures

Important data includes environment defaults for `CFG_RELEASE` and `CFG_RELEASE_CHANNEL`, tasks `build-bin`, `build-bins`, `install`, `release`, `test`, `test-all`, `test-ignored`, and aliases `b`, `bb`, `bins`, `c`, and `t`.

## Control Flow

cargo-make resolves aliases and dependencies, injects environment variables, and runs the configured Cargo commands for build, install, release, and tests.

## Dependencies

It depends on cargo-make, Cargo, rustfmt's manifest, and `Cargo.lock` for locked installation.

## Integration Points

It integrates with local rustfmt development workflows and mirrors parts of CI's build/test behavior.

## Risks

Risks include aliases pointing to undefined tasks from cargo-make defaults, release/test flags drifting from CI, and accidental unlocked builds outside the install task.

## Test and Build Signals

Signals are successful `cargo make build-bin`, `cargo make test-all`, and `cargo make install` in the rustfmt tree.

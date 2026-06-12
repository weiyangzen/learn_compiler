# Research: sources/rustfmt/check_diff/Cargo.lock

## Purpose

This lockfile pins the Cargo dependency graph for the `check_diff` test crate.

## Important APIs and Data Structures

The important data is Cargo lockfile package metadata for `check_diff`. The graph pins CLI, diff, walking/ignore, tracing, tempdir, TOML, and concurrency crates used by the diff-check helper.

## Control Flow

Cargo consumes the lockfile after reading the manifest, verifies the pinned graph, and uses it for reproducible test builds. There is no executable control flow in the file.

## Dependencies

It depends on Cargo's lockfile format and the adjacent manifest. Registry checksums or local path package entries are interpreted by Cargo.

## Integration Points

It integrates with `--locked` test builds and prevents dependency resolution drift in backend smoke tests.

## Risks

The risk is metadata skew after manifest changes or lockfile format churn from a different Cargo version.

## Test and Build Signals

Signals are `cargo metadata --locked` and `cargo check --locked` in the owning test directory.

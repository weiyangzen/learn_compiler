# Research: sources/rust/src/tools/miri/bench-cargo-miri/unicode/Cargo.lock

## Purpose

This lockfile pins the dependency graph for the `unicode` benchmark crate.

## Important APIs and Data Structures

It uses lockfile format version 4. The root `unicode 0.1.0` package depends on `unicode-xid`, pinned as `unicode-xid 0.2.6` with its crates.io checksum.

## Control Flow

Cargo resolves the manifest's `unicode-xid = "0.2.3"` to the pinned version and builds that dependency before running the benchmark.

## Dependencies

It depends on Cargo lockfile semantics, crates.io checksums, and the adjacent manifest.

## Integration Points

The file integrates with the Unicode XID benchmark and keeps the character classification implementation stable across runs.

## Risks

Updating `unicode-xid` can alter Unicode tables and benchmark performance. Lockfile format changes can add churn unrelated to Miri.

## Test and Build Signals

Signals are `cargo check --locked` and successful benchmark execution under cargo-miri.

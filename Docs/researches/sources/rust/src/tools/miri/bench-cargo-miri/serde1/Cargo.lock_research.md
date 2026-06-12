# Research: sources/rust/src/tools/miri/bench-cargo-miri/serde1/Cargo.lock

## Purpose

`sources/rust/src/tools/miri/bench-cargo-miri/serde1/Cargo.lock` pins dependencies for the `serde1` JSON deserialization benchmark.

## Important APIs and Data Structures

The lockfile uses format version 4. The root package is `cargo-miri-test 0.1.0` with dependencies on `serde` and `serde_json`. Pinned transitive packages include `serde 1.0.228`, `serde_core`, `serde_derive`, `serde_json 1.0.149`, `itoa`, `memchr`, `proc-macro2`, `quote`, `syn`, `unicode-ident`, and `zmij`.

## Control Flow

Cargo reads the lockfile to build a stable serde/serde_json graph before running the benchmark. Proc-macro dependencies are built for derive expansion, then the benchmark binary is interpreted by Miri.

## Dependencies

It depends on Cargo lockfile semantics, crates.io checksums, the adjacent manifest, and serde's derive/proc-macro stack.

## Integration Points

This file integrates with the serde benchmark crate and with cargo-miri's support for dependencies, proc macros, and threaded or repeated JSON parsing workloads.

## Risks

Updating serde or serde_json can alter parser behavior, derive expansion, compile time, and interpreter workload. Lockfile drift can also hide whether changes came from Miri or dependency updates.

## Test and Build Signals

Signals are `cargo check --locked`, `cargo run --locked`, and `./miri bench`. Stale lockfiles fail under `--locked` before the benchmark runs.

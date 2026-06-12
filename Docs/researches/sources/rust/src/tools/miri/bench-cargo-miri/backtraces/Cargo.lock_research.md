# Research: sources/rust/src/tools/miri/bench-cargo-miri/backtraces/Cargo.lock

## Purpose

This lockfile pins the dependency graph for the `backtraces` benchmark crate, which exercises stack frame capture and symbol resolution under Miri.

## Important APIs and Data Structures

It uses lockfile format version 4. The root `backtraces` package depends on `backtrace`; transitive pinned packages include `addr2line`, `gimli`, `object`, `miniz_oxide`, `adler2`, `cfg-if`, `libc`, `memchr`, `rustc-demangle`, and `windows-link`.

## Control Flow

Cargo resolves `backtrace = "0.3.65"` from the manifest to the pinned `backtrace 0.3.76` package and then builds the transitive graph. No code executes from this file directly.

## Dependencies

Dependencies are Cargo's lock parser, crates.io checksums, and the adjacent benchmark manifest. The graph includes platform-sensitive backtrace support through `libc` and Windows linker metadata.

## Integration Points

It integrates with `bench-cargo-miri/backtraces/src/main.rs` and `./miri bench`, ensuring the benchmark workload remains tied to a stable symbolization stack.

## Risks

Backtrace dependency updates can substantially change the amount of debug-info parsing and native/platform code Miri sees. Lockfile format or checksum changes should be reviewed with benchmark comparability in mind.

## Test and Build Signals

Signals are `cargo check --locked` and running the backtraces benchmark under cargo-miri. Cargo will fail early if the lockfile is stale relative to the manifest.

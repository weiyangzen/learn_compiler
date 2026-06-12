# Research: sources/rust/src/tools/rustfmt/Makefile.toml

## Purpose
This cargo-make configuration provides convenience tasks for building, installing, releasing, and testing rustfmt with consistent environment defaults.

## Important APIs/Data Structures
The `[env]` section derives `CFG_RELEASE` and `CFG_RELEASE_CHANNEL` from cargo-make's Rust version/channel variables unless already set. Task definitions include `build-bin`, `build-bins`, `install`, `release`, `test`, `test-all`, and `test-ignored`, plus short aliases such as `bb`, `bins`, and `t`.

## Control Flow
Each task invokes `cargo` with a fixed argument list. `test-all` first runs `build-bin`, then dispatches `test` and `test-ignored`. `install` uses `--locked`, which ties execution to `Cargo.lock`.

## Dependencies
The file depends on cargo-make task semantics, Cargo, and environment variables describing the compiler channel. It does not define custom scripts.

## Integration Points
The build-bin task maps to the `rustfmt` and `cargo-fmt` binary declarations in `Cargo.toml`. The release and install tasks are developer workflows around the same crate.

## Risks
Task names are convenience wrappers and may drift from CI if CI commands change. The release task has a tab-indented line but remains TOML array content, so formatting-only changes should be careful.

## Test/Build Signals
Successful `cargo make build-bin`, `cargo make build-bins`, `cargo make test-all`, and `cargo make install` are the intended signals.

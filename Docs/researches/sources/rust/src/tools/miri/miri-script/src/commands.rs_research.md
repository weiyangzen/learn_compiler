# Research: sources/rust/src/tools/miri/miri-script/src/commands.rs

## Purpose

This file implements the operational behavior for every `miri-script` subcommand. It handles auto-actions, toolchain installation, build/check/doc/clippy/test/run/fmt, benchmarking, sysroot setup, and the squash helper for interactive rebases.

## Important APIs/Data Structures

- `impl MiriEnv::build_miri_sysroot` builds `miri`, `cargo-miri`, and runs `cargo miri setup --print-sysroot`.
- `Command::exec` dispatches the parsed CLI command to concrete methods.
- `Command::auto_actions` reacts to marker files such as `.auto-toolchain`, `.auto-fmt`, `.auto-clippy`, and `.auto-everything`.
- `BenchResult` serializes hyperfine mean/stddev data for baseline comparison.
- `Command::squash_sequence_editor` edits Git's rebase todo when invoked through `GIT_SEQUENCE_EDITOR`.

## Control Flow

`exec` first runs applicable auto-actions, then matches the command variant. Build-like commands create `MiriEnv` and call helper methods from `util.rs`. `test` optionally prepares coverage, builds a sysroot, sets harness env vars, and runs the UI test target. `run` builds the sysroot and miri binary, merges `MIRIFLAGS`, and either invokes the binary directly or routes through the UI test harness for dependency/native modes. `bench` optionally installs Miri, runs hyperfine per benchmark, and saves or compares JSON baselines.

## Dependencies

This file depends on `anyhow`, `xshell`, `path_macro`, `serde`, `serde_json`, `tempfile`, `walkdir`, shell splitting, and utility functions in `util.rs`. External command dependencies include Cargo, rustup, `rustup-toolchain-install-master`, Git, hyperfine, rustfmt, and cargo-miri.

## Integration Points

`src/main.rs` parses `Command` and calls `exec`. The Bash wrapper calls into this binary for all local workflows. The functions in this file integrate with Miri's root crate, `cargo-miri`, `miri-script`, `bench-cargo-miri`, UI tests, and coverage reporting.

## Risks

The command layer shells out heavily, so environment variables and toolchain state can change behavior. Auto-actions can make otherwise simple commands unexpectedly run toolchain/fmt/clippy unless `MIRI_AUTO_OPS=no`. Benchmark command quoting is platform-sensitive. `squash` fetches from upstream and runs an interactive rebase, so failures must be handled carefully.

## Test/Build Signals

Relevant signals are `./miri build`, `./miri check`, `./miri clippy`, `./miri test`, `./miri run`, `./miri fmt`, `./miri doc`, and `./miri bench`. Coverage-specific behavior is tested via `./miri test --coverage`, assuming LLVM tools are present in the active toolchain.

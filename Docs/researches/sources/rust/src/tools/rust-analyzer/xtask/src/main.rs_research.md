# Research: sources/rust/src/tools/rust-analyzer/xtask/src/main.rs

## Purpose
This file is the `xtask` binary entry point. It wires parsed CLI subcommands to the corresponding maintenance task modules.

## Important APIs/Data Structures
`main` parses `flags::Xtask`, creates an `xshell::Shell`, changes to `project_root`, and matches on `XtaskCmd`. Helpers include `project_root`, `run_fuzzer`, `date_iso`, and `is_release_tag`.

## Control Flow
After setup, each subcommand delegates to its module's `run` method or inline handling. The `bb` command builds a release rust-analyzer with jemalloc and copies it to `target/rust-analyzer-<suffix>`. `run_fuzzer` ensures `cargo-fuzz`, verifies nightly Rust, and runs parser fuzzing.

## Dependencies
It depends on modules `flags`, `codegen`, `dist`, `install`, `metrics`, `pgo`, `publish`, `release`, `tidy`, and `util`, plus `anyhow`, `xshell`, and environment/path APIs.

## Integration Points
This is the central dispatch point for `cargo xtask`. `project_root` is reused by codegen and other modules to locate repository files.

## Risks
Subcommands inherit the process working directory change to project root. Fuzzer support requires nightly and cargo-fuzz. The release-tag helper only checks date-like shape, not calendar validity.

## Test/Build Signals
Build `xtask` or run `cargo xtask --help` for dispatch-level validation. Module-specific commands provide deeper signals.

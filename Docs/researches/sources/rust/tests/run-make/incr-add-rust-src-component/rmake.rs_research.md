# Research: sources/rust/tests/run-make/incr-add-rust-src-component/rmake.rs

## Purpose
This is the run-make orchestration script for the `incr-add-rust-src-component` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the incr add rust src component scenario rather than defining the scenario payload itself. The file has 131 lines and touches incremental compilation state, touches dependency-file output. Initial content cues: `use std::path::Path;`; `use run_make_support::rfs::read_dir_entries;`; `use run_make_support::{bare_rustc, path, rfs, run};`

## Important APIs/Data Structures
- function `shallow_symlink_dir`
- function `recreate_dir`
- function `main`
- struct `Symlink`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::path::Path`
- Rust `use run_make_support::rfs::read_dir_entries`
- Rust `use run_make_support::{bare_rustc, path, rfs, run}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.

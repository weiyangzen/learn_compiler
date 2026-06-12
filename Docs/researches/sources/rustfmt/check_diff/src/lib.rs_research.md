# Research: sources/rustfmt/check_diff/src/lib.rs

## Purpose
Implements the `check_diff` library used to compare formatting output from two rustfmt binaries, typically main versus a feature branch. It also owns the helper workflow for cloning rustfmt, building both binaries, cloning test repositories, discovering Rust files, and collecting formatting diffs.

## Important APIs/data structures
Key public types are `Edition`, `StyleEdition`, `FormatCodeError`, `CreateDiffError`, `CheckDiffError`, `GitError`, `Diff`, `CheckDiffRunners`, `CodeFormatter`, `RustfmtRunner`, `Repository`, and `RustFmtFileFinder`. `CodeFormatter` abstracts formatting from code or path; `RustfmtRunner` is the concrete process-backed formatter; `Diff` lazily renders a `diffy` patch.

## Control flow
`compile_rustfmt` clones rustfmt, adds/fetches the feature remote, builds the main binary, switches to the feature ref, and builds the feature binary. `check_diff` spawns producer threads that enumerate `.rs` files per repository and worker threads that call `check_diff_for_file`; only non-empty diffs are accumulated.

## Dependencies
Uses `git`, `cargo`, and `rustc` commands, plus `tempfile`, `tracing`, `walkdir`, `ignore`, `toml`, `crossbeam_channel`, and `diffy`. Dynamic library lookup depends on OS-specific environment variable names such as `LD_LIBRARY_PATH`, `PATH`, or `DYLD_FALLBACK_LIBRARY_PATH`.

## Integration points
Consumed by `check_diff/src/main.rs` and tests. It integrates with rustfmt command-line flags including `--edition`, `--style-edition`, `--unstable-features`, `--skip-children`, `--emit=stdout`, and inline `--config`.

## Risks
`build_rustfmt_from_src` checks spawn success but not build exit status, so a failed cargo build that exits normally as a process could be followed by a failed copy. `create_config_arg` appears to omit `DEFAULT_CONFIG` when custom configs are provided despite capacity planning for it. Global `set_current_dir` is process-wide and can interact badly with parallel tests or callers.

## Test/build signals
Unit tests in `check_diff/tests` cover directory changes, cloning, file discovery, and basic diff/no-diff behavior with fake formatters. Real end-to-end behavior requires network, git, cargo, rustc, and successful rustfmt builds.

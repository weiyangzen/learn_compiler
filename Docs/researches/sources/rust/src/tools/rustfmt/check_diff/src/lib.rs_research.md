# Research: sources/rust/src/tools/rustfmt/check_diff/src/lib.rs

## Purpose
This library implements the reusable engine behind `check_diff`: build two rustfmt binaries, clone repositories, find Rust files, format each file with both binaries, and collect formatting diffs.

## Important APIs/Data Structures
Key public types are `Edition`, `StyleEdition`, `FormatCodeError`, `CreateDiffError`, `CheckDiffError`, `GitError`, `Diff`, `CheckDiffRunners`, `CodeFormatter`, `RustfmtRunner`, `Repository`, and `RustFmtFileFinder`. `Diff` renders a `diffy` patch and reports whether it has hunks. `CodeFormatter` abstracts real rustfmt runners and test fakes.

## Control Flow
`compile_rustfmt` clones upstream rustfmt, adds/fetches a feature remote, builds main, switches to the feature ref or commit, and builds the feature binary. `check_diff` creates producer threads per repository to discover files and worker threads to format files. `check_diff_for_file` treats real output differences as errors but logs formatter failures as non-diff outcomes.

## Dependencies
The module depends on git/cargo/rustc subprocesses, `tempfile`, `walkdir`, `diffy`, `crossbeam-channel`, `ignore`, `toml`, and `tracing`.

## Integration Points
The executable imports `compile_rustfmt`, `clone_repositories_for_diff_check`, and `check_diff`. Tests use `CodeFormatter` fakes and filesystem helpers.

## Risks
`build_rustfmt_from_src` only checks whether spawning cargo succeeds, not whether the build status succeeded before copying the binary. The library changes the process current directory, which can affect callers and tests. Network and git failures are expected operational risks.

## Test/Build Signals
Unit tests cover file discovery and diff collection with fake formatters; git clone tests require network access. Full validation requires running the CLI against a fork/branch.

# Research: sources/rust/src/tools/rustfmt/check_diff/src/main.rs

## Purpose
This executable is the command-line front end for the rustfmt format-diff harness. It compares a feature branch's rustfmt output against main across a curated repository list.

## Important APIs/Data Structures
`REPOS` is a fixed list of rust-lang and ecosystem repositories. `CliInputs` uses `clap::Parser` and includes remote URL, feature branch, language edition, style edition, optional commit hash, rustfmt config overrides, and worker thread count.

## Control Flow
`main` initializes tracing from `CHECK_DIFF_LOG`, parses arguments, creates a temporary directory, compiles two rustfmt binaries through `compile_rustfmt`, clones the target repositories, runs `check_diff`, logs each diff, and returns success only when no diffs are found.

## Dependencies
It depends on the local `check_diff` library, `clap`, `tempfile`, `tracing`, and `tracing-subscriber`. Runtime dependencies include network access, git, cargo, rustc, and enough disk space for cloned repositories and built rustfmt binaries.

## Integration Points
The binary wires together all exported library operations and provides the operational interface for maintainers evaluating formatting changes.

## Risks
The repository list is large and network-heavy, so runs can be slow or flaky. The default worker count of 16 can stress CPU and I/O. Exit status collapses many operational failures into generic failure.

## Test/Build Signals
`cargo build --locked` validates CLI compilation. Practical validation is invoking the binary with a rustfmt fork and branch and observing either no diff logs or detailed patch output.

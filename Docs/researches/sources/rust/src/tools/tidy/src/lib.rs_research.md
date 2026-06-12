# Research: sources/rust/src/tools/tidy/src/lib.rs

## Purpose

`lib.rs` is the public library surface for the tidy tool. It defines shared helper macros/functions and re-exports all tidy check modules so the binary and related tools can call them.

## Important APIs and Data Structures

Important items are the `static_regex!` macro, exported `t!` macro, `git_diff`, `files_modified_batch_filter`, `files_modified`, and the module declarations for each tidy check. `static_regex!` creates a `LazyLock<Regex>` for repeated regex use. `t!` unwraps `Result` values with contextual panic messages.

## Control Flow

The helper functions are small utilities. `git_diff` runs `git diff <base> <extra_arg>` and returns stdout if the command can be executed. `files_modified_batch_filter` either keeps all items on CI/no-base/failure, or filters a mutable item list to entries matching modified files from `git diff --name-status`. `files_modified` wraps that batch helper for a boolean predicate.

## Dependencies

The file depends on `std::process::Command`, `std::ffi::OsStr`, `regex` through macros, and every declared tidy module. Some helpers assume Git output format.

## Integration Points

`main.rs` imports `tidy::*` and calls modules declared here. Several checks use `static_regex!`, `t!`, and modified-file helpers, especially diff-sensitive checks such as `rustdoc_json`.

## Risks

`files_modified_batch_filter` only keeps `M` status files, so additions/renames are intentionally ignored for its current callers but would be wrong for some future uses. The helper falls back to assuming all files modified in uncertain cases, avoiding false negatives at the cost of extra checks.

## Test and Build Signals

The build signal is compiling the tidy crate and running `x test tidy`. Any module declaration mismatch or macro breakage appears as tidy build failures.

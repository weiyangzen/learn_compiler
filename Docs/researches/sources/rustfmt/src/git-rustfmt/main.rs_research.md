# Research: sources/rustfmt/src/git-rustfmt/main.rs

## Purpose

This binary formats Rust files changed in recent Git commits or, with `-u`, currently uncommitted Rust files. It is a Git-oriented wrapper around the rustfmt library API.

## Important APIs and Data Structures

- `prune_files` removes files covered by formatting a parent `mod.rs` or `lib.rs`, while preserving `src/bin` entries.
- `git_diff` runs `git diff` against `HEAD~N` unless `N` is zero.
- `get_files` extracts Rust paths from diff `+++ b/...` lines.
- `fmt_files` loads config, creates a rustfmt `Session`, formats each file, prints warnings, and computes an exit code.
- `NullOptions` satisfies the `CliOptions` trait for config loading.
- `Config` stores parsed wrapper options: commit count and whether uncommitted changes are allowed.

## Control Flow

`main` initializes tracing, parses getopts flags, builds `Config`, checks for uncommitted files unless `-u` was passed, obtains a diff, extracts files, prunes redundant module children, formats each remaining file, and exits with the formatting status.

`check_uncommitted` uses `git ls-files --others --modified --exclude-standard` to prevent accidental formatting over dirty work. `fmt_files` calls rustfmt directly through library APIs rather than spawning a separate command.

## Dependencies

The binary depends on nightly rustc-private support, `getopts`, `rustfmt_nightly`, `tracing`, `tracing_subscriber`, and standard environment, path, process, I/O, and string parsing APIs.

## Integration Points

This is both a Git integration and a rustfmt library client. It uses `load_config`, `Session`, `Input::File`, `FormatReportFormatterBuilder`, and `Session::has_no_errors`. Its file discovery depends on Git diff output shape and repository-relative paths.

## Risks

The `--check` option is declared but `unimplemented!`, so using it will panic. Git command failures are handled with `expect` rather than structured diagnostics. `get_files` is a simple string filter and ignores renames, deletions, nonstandard diff prefixes, and copied files beyond the `+++ b/` pattern. `prune_files` assumes module-tree coverage from `mod.rs` and `lib.rs`, which can miss edge cases in modern module layouts.

## Test and Build Signals

There are no local tests. Build requires nightly support because the binary enables `rustc_private`. Runtime signals are exit code `0` for successful formatting and `1` if the rustfmt session reports errors; warnings are printed through `FormatReportFormatterBuilder`.

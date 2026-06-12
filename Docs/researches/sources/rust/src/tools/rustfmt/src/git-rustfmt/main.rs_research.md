# Research: sources/rust/src/tools/rustfmt/src/git-rustfmt/main.rs

## Purpose

This file implements `git-rustfmt`, a helper binary that finds Rust files changed in recent git commits or in the working tree, prunes redundant module children, and formats those files through the rustfmt library API.

## Important APIs/Data Structures

- `prune_files`: removes child module files when a containing `mod.rs` or `lib.rs` is already selected, except under `src/bin`.
- `git_diff`: runs `git diff` against `HEAD~<commits>` unless commits is `"0"`.
- `get_files`: extracts Rust paths from `+++ b/...` diff lines.
- `fmt_files`: loads rustfmt config, creates a `Session`, formats each selected file, prints reports, and returns an exit code.
- `NullOptions`: `CliOptions` implementation used only to satisfy `load_config` typing; all methods are unreachable.
- `uncommitted_files` and `check_uncommitted`: detect modified/untracked Rust files and block operation unless `-u` is passed.
- `make_opts`: builds getopts CLI options.
- `Config`: local CLI config with commit count and uncommitted flag.

## Control Flow

`main` initializes tracing, parses options, builds `Config`, checks for uncommitted Rust files unless allowed, obtains git diff output, extracts Rust files, prunes redundant file paths, formats the selected files, and exits with the resulting code.

`Config::from_args` handles help, rejects extra positional arguments, parses an optional numeric commit count, sets `uncommitted` for `-u`, and leaves `-c/--check` unimplemented.

`fmt_files` loads config relative to the current directory, formats each file through `Session::format(Input::File(...))`, prints formatted diagnostic reports for warnings, and marks exit code 1 when the session has errors.

## Dependencies

The file depends on `rustfmt_nightly` library APIs: `load_config`, `Session`, `Input`, `FormatReportFormatterBuilder`, `CliOptions`, and version/edition types. It uses `getopts` for CLI parsing, `tracing` for debug logging, and standard process/path/env/io modules for git and stdout integration.

## Integration Points

This helper integrates directly with git command output and the rustfmt library rather than shelling out to the rustfmt executable. It uses the same report formatter as other rustfmt callers. Its file-pruning logic assumes Rust module conventions around `mod.rs`, `lib.rs`, and `src/bin`.

## Risks

- `git_diff`, `uncommitted_files`, and config loading use `expect`/`unwrap`, so operational failures panic instead of returning structured errors.
- `--check` is advertised but `unimplemented!()`.
- `get_files` only understands unquoted `+++ b/` diff lines ending in `.rs`.
- `prune_files` uses string prefix logic and fixed six-character trimming for `mod.rs`/`lib.rs`, which is concise but sensitive to path conventions.
- Exit-code handling relies on cumulative `Session` state; formatting multiple files after an early error may continue but still exits 1.

## Test/Build Signals

There are no local tests in this file. Useful signals are manual or integration runs in a git repository, correct linking with `rustc_private`/`rustfmt_nightly`, config loading from the current directory, and report rendering through `FormatReportFormatterBuilder`.

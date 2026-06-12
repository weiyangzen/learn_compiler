# Research: sources/rust/src/bootstrap/src/core/config/flags.rs

## Purpose
This file defines the command-line interface for Rust bootstrap's `x.py` entry point. It maps global options and subcommands into the `Flags` and `Subcommand` types, using `clap` to parse arguments, render help, validate the CLI shape, and generate shell completions.

## Important APIs/Data Structures
- `Flags` is the top-level parsed CLI structure. It contains global bootstrap options such as `--config`, `--build-dir`, `--host`, `--target`, `--stage`, `--jobs`, `--set`, `--ci`, profile-guided optimization knobs, output controls, and trailing subcommand arguments.
- `Subcommand` enumerates all supported `x.py` commands: `build`, `check`, `clippy`, `fix`, `fmt`, `doc`, `test`, `miri`, `bench`, `clean`, `dist`, `install`, `run`, `setup`, `vendor`, and `perf`.
- `Color` and `Warnings` are clap `ValueEnum`s that normalize color and warning-policy options.
- `Flags::parse` wraps `clap::Parser::parse_from` after inserting the synthetic `x.py` program name through `normalize_args`.
- `Flags::try_parse_verbose_help` detects `<cmd> -h -v` and asks `Builder::get_help` for path help.
- `Subcommand` helper methods expose semantic details to the rest of bootstrap, including `kind`, `test_target`, `fail_fast`, `compiletest_rustc_args`, `extra_checks`, `timings`, `vendor_sync_args`, and test-mode toggles.
- `get_completion` regenerates a completion script for a dynamic `clap_complete::Generator` and returns new content only when it differs from the current file.
- `top_level_help` renders clap's top-level help text.

## Control Flow
The normal path is `Flags::parse(args)`, which prepends `x.py`, delegates to clap, and returns a fully parsed `Flags`. Bootstrap later passes these flags into `Config::parse`, which is outside this file but directly referenced by `try_parse_verbose_help`. For verbose help, this file performs a small pre-parse with a reduced `HelpVerboseOnly` parser; when matched, it builds a minimal `Config` and `Build`, then prints available paths for the requested `Kind`.

`Subcommand::kind` converts the CLI enum into builder `Kind`, while the other accessors avoid pattern matching throughout the rest of the bootstrap code. Test subcommands are normalized by `test_target`: deprecated `--no-doc` is folded into `--all-targets`, and incompatible combinations of `--all-targets`, `--doc`, and `--tests` panic early.

## Dependencies
The file depends on `clap` and `clap_complete` for parsing, help rendering, and completion generation. It also depends on bootstrap internals: `PerfArgs`, setup `Profile`, builder `Kind`/`Builder`, config `Config`, `TargetSelectionList`, `Build`, `CodegenBackendKind`, and `TestTarget`.

## Integration Points
`Config::parse` consumes `Flags`; builder dispatch uses `Subcommand::kind`; test and documentation build steps read the accessor methods to decide behavior. `get_completion` is used by completion generation workflows and is sensitive to clap's command model.

## Risks
The CLI is a high-fanout interface: renaming fields, changing clap attributes, or changing defaults can break scripts and CI. Some helper methods intentionally preserve compatibility, such as `--no-doc`; removing them requires migration. `compiletest_rustc_args` splits strings on whitespace, so quoted multiword values are not preserved as shell-like units. The verbose-help path constructs config/build state while printing help, so it can trigger submodule/config side effects.

## Test/Build Signals
`sources/rust/src/bootstrap/src/core/config/tests.rs` includes `clap_verify`, which runs `Flags::command().debug_assert()`, plus tests for clippy rule ordering, test defaults, explicit stage parsing, excludes, jobs precedence, and `--ci`. CLI regressions should show up through bootstrap unit tests and through `x.py` command snapshots elsewhere in the bootstrap tree.

# Research: sources/rust/src/tools/clippy/clippy_dev/src/main.rs

## Purpose

`main.rs` is the CLI entry point for `cargo dev`. It defines all developer subcommands with Clap, locates the Clippy checkout, switches into it, validates lint names, and dispatches commands to implementation modules.

## Important APIs and Data Structures

Important items include `Dev`, `DevCommand`, `SetupCommand`, `SetupSubcommand`, `RemoveCommand`, `SyncCommand`, `ReleaseCommand`, and `lint_name`. Subcommands cover bless notice, dogfood, fmt, update_lints, new_lint, setup/remove, serve, lint, rename_lint, uplift, deprecate, sync, and release.

## Control Flow

`main` parses CLI arguments, discovers Clippy metadata through `ClippyInfo::search_for_manifest`, changes current directory to the Clippy path, then matches the selected command. Commands call modules such as `dogfood`, `fmt`, `new_lint`, `edit_lints`, `setup`, `serve`, `lint`, `sync`, and `release`.

## Dependencies

The file depends on `clap` derive macros, `clippy_dev` library exports, environment current-directory APIs, and all command implementation modules.

## Integration Points

This binary is the user-facing interface for CI commands like `cargo dev update_lints --check`, `cargo dev fmt --check`, and `cargo dev new_lint`, plus maintainer workflows for setup, lint lifecycle, sync, and release.

## Risks

CLI compatibility depends on Clap attributes and subcommand names. `lint_name` normalizes hyphens to underscores and rejects prefixes; changing it affects rename/deprecate/uplift workflows. Commands assume they can operate from the repository root after `set_current_dir`.

## Test and Build Signals

Signals include `cargo dev --help` rendering expected commands, CI dev workflow passing, valid lint-name rejection messages, and each dispatched command operating from the discovered Clippy checkout.

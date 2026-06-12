# Research: sources/rust-clippy/clippy_dev/src/main.rs

## Purpose
This is the `cargo dev` CLI entrypoint. It defines subcommands, validates arguments, finds the Clippy checkout root, changes into it, and dispatches to command modules.

## Important APIs/data structures
Important types are `Dev`, `DevCommand`, `SetupCommand`, `SetupSubcommand`, `RemoveCommand`, `SyncCommand`, and `ReleaseCommand`, all built with `clap`. `lint_name` normalizes dash-separated names and rejects namespace prefixes or invalid characters.

## Control flow
`main` parses CLI args, locates Clippy via `ClippyInfo::search_for_manifest`, sets the current directory to the project root, then matches each subcommand. Lint metadata operations run inside `new_parse_cx`; setup/remove commands delegate to the relevant setup module; direct operational commands delegate to `dogfood`, `fmt`, `lint`, `serve`, `sync`, or `release`.

## Dependencies
It depends on the `clippy_dev` library exports, `clap`, and process-wide current-directory mutation.

## Integration points
Every public command in the selected files is exposed here. CLI constraints, defaults, and value parsers protect lower-level functions from malformed options.

## Risks
Changing the process current directory is global. Some validation is CLI-only, so programmatic callers of lower-level modules would need their own checks.

## Test/build signals
Compilation validates the subcommand schema. Runtime signals are the delegated command outputs and exit statuses.

# Research: sources/rustup/src/cli/rustup_mode.rs

## Purpose

`rustup_mode.rs` is the main clap-driven implementation of the `rustup` command. It defines the command tree, parses arguments, configures runtime behavior, and dispatches to toolchain, target, component, override, docs, completions, self-update, and settings operations.

## Important APIs and Data Structures

- `Rustup` is the root clap parser with `verbose`, `quiet`, optional `+toolchain`, and `subcmd`.
- `RustupSubcmd` enumerates top-level commands such as `Install`, `Toolchain`, `Default`, `Show`, `Update`, `Check`, `Target`, `Component`, `Override`, `Run`, `Which`, `Doc`, `Self_`, `Set`, and `Completions`.
- Supporting enums and structs include `ShowSubcmd`, `ToolchainSubcmd`, `CheckOpts`, `UpdateOpts`, `UninstallOpts`, `TargetSubcmd`, `ComponentSubcmd`, `OverrideSubcmd`, `SelfSubcmd`, `SetSubcmd`, `DocPage`, and `CompletionCommand`.
- Core functions include `main()`, `default_()`, `check_updates()`, `update()`, `run()`, `which()`, `show()`, target/component handlers, override handlers, `doc()`, `set_auto_self_update()`, and `output_completion_script()`.

## Control Flow

`main()` cleans up stale self-updaters, parses clap arguments, prints clap-rendered help/version/errors with appropriate streams, updates the console filter, constructs `Cfg`, stores the optional plus-toolchain override, and matches on the subcommand. Command handlers then call into configuration, distribution, toolchain, install, documentation, and self-update APIs.

The update path distinguishes explicit toolchain installs from active-toolchain installation and full update-all behavior. Check mode concurrently fetches channel manifests with progress bars and optionally checks rustup's own version. Target and component commands downcast to distributable toolchains when manifest data is needed, with custom toolchain fallbacks for list operations.

## Dependencies

The module depends on clap, clap completion, styles, futures streams, indicatif, itertools, Tokio semaphores, tracing, `Cfg`, distribution types, download config, install methods, process terminals, toolchain name types, utilities, common helpers, help text, self-update, and topical docs.

## Integration Points

This is the primary consumer of `common.rs`, `help.rs`, `proxy_mode.rs`-compatible toolchain resolution semantics, and `self_update.rs`. Its docs command integrates with local documentation paths, while completions integrate with clap's generated shell scripts.

## Risks

The command tree is large, so parser/help drift is easy. Update and check commands combine network work, progress output, self-update policy, and exit-code aggregation. Component and target operations must distinguish custom and distributable toolchains. `+toolchain` parsing has a custom error path to avoid confusing invalid subcommands with overrides. Broken-pipe handling is deliberately applied only around output-heavy commands.

## Test and Build Signals

Signals include CLI UI snapshots for every subcommand's help and errors, update/check exit codes including `UPDATES_AVAILABLE`, target/component list/add/remove behavior, override persistence, docs path/topic resolution, completion generation, quiet/verbose filtering, and cfg-feature builds for Windows and non-Windows command availability.

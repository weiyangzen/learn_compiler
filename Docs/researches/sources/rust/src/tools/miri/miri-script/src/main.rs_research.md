# Research: sources/rust/src/tools/miri/miri-script/src/main.rs

## Purpose

This is the entry point and CLI definition for the `miri-script` maintenance binary. It declares every supported subcommand and global parsing behavior, then dispatches to `commands.rs`.

## Important APIs/Data Structures

- `Command` is a `clap::Subcommand` enum covering `install`, `build`, `check`, `clippy`, `test`, `run`, `doc`, `fmt`, `bench`, `toolchain`, and `squash`.
- `Cli` is the top-level parser with environment-variable help text.
- `Command::add_remainder` appends arguments after `--` to subcommands that accept trailing flags.
- Feature arguments use comma splitting and `ArgAction::Append`.

## Control Flow

`main` first checks whether it is running as the Git sequence editor and delegates to `Command::squash_sequence_editor` if so. Otherwise it splits raw args at `--`, parses the part before `--` with clap, attaches the remainder to the selected command, then calls `command.exec()`.

## Dependencies

The module depends on `anyhow`, `clap`, and sibling modules `commands`, `coverage`, and `util`.

## Integration Points

The Bash `miri` wrapper builds and invokes this binary. `commands.rs` provides the implementation for all parsed variants. Git rebase integration depends on the `MIRI_SCRIPT_IS_GIT_SEQUENCE_EDITOR` environment variable.

## Risks

The custom `--` splitting must match user expectations for passing flags to Miri, Cargo, or test harnesses. `Bench` and `Squash` intentionally reject extra `--` remainders, while most command variants accept them. Adding new command variants requires updating `add_remainder` and `Command::exec`.

## Test/Build Signals

Signals include `./miri --help`, per-subcommand help, and commands with trailing arguments such as `./miri test -- --ignored` or `./miri run -- <program args>`.

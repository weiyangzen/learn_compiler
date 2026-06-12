# Research: sources/rustup/tests/suite/cli_rustup_init_ui.rs

## Purpose
This file is a focused UI snapshot test harness for `rustup-init` and, on non-Windows platforms, `rustup-init.sh`. It validates help output and an unknown-argument error with colored terminal rendering.

## Important APIs and Data Structures
- `test_help` runs the `rustup-init` binary with `RUSTUP_TERM_COLOR=always`, a temporary HOME, and expected success.
- `test_error` runs `rustup-init` for failure cases and compares stderr snapshots.
- `test_sh_help` runs the repository `rustup-init.sh` script for shell-installer help output on non-Windows platforms.
- `snapbox::Data::read_from` loads expected `.term.svg` snapshots from `tests/suite/cli_rustup_init_ui`.
- `snapbox::cmd::Command` provides the process runner and assertion API.

## Control Flow
Each helper creates a `home-ro` directory under `CARGO_TARGET_TMPDIR`, sets it as HOME to avoid requiring an installed rustup configuration, runs the target command, and compares stdout or stderr to a terminal SVG fixture. The concrete tests cover `rustup-init --help`, `rustup-init --random`, and `rustup-init.sh --help` where the shell script is available.

## Dependencies
- Built `rustup-init` from `snapbox::cmd::cargo_bin!`.
- Repository-local `rustup-init.sh` for non-Windows shell help tests.
- Snapshot files under `tests/suite/cli_rustup_init_ui` and one error snapshot path shared through `tests/suite/cli_rustup_ui`.
- Environment variables `CARGO_TARGET_TMPDIR`, `CARGO_MANIFEST_DIR`, `HOME`, and `RUSTUP_TERM_COLOR`.

## Integration Points
The tests integrate command-line parser output, terminal-color rendering, installer binary naming, and shell-script wrapper behavior. They intentionally avoid constructing a normal rustup `Config`, using a controlled HOME because installed rustup expects `~/.rustup/settings.toml`.

## Risks
- Snapshot fixtures are sensitive to terminal styling, command-help wording, wrapping, and color output.
- The error helper references the `cli_rustup_ui` snapshot directory, so snapshot organization changes can break it even though this file's nominal fixture directory is `cli_rustup_init_ui`.
- Shell-script tests are skipped on Windows and therefore do not protect Windows-specific wrapper behavior.

## Test and Build Signals
Passing tests confirm that installer help/error UI remains stable in colored terminal mode and that the shell wrapper presents matching help on supported platforms. Failures usually mean CLI help text, clap formatting, color rendering, or snapshot fixture paths changed.

# Research: sources/rustup/tests/suite/cli_inst_interactive.rs

## Purpose

This integration test file verifies the interactive `rustup-init` installer. It drives real subprocesses with piped stdin to test prompts, defaults, cancellation, path modification choices, component arguments, warnings, existing-tool detection, no-toolchain installs, and noninstallable toolchains.

## Important APIs/Data Structures

- `run_input` and `run_input_with_env` spawn a configured command, write scripted stdin, capture stdout/stderr, and return `Assert`.
- `CliTestContext` and `Scenario` provide isolated environments and mock distribution content.
- `Config::cmd` and `Config::env` construct the subprocess environment.
- `SanitizedOutput` converts process output into assertion-ready strings.
- `raw::append_file` and `raw::write_file` create fake existing tools and settings files.
- Windows-only `RegistryGuard` and `USER_PATH` protect PATH registry state when path modification is tested.

## Control Flow

Tests spawn `rustup-init` rather than using the in-process runner because interactive behavior depends on subprocess stdin/stdout/stderr. The scripted input selects default installation, advanced customization, cancellation, specific toolchains, profile choices, and PATH modification answers.

After install flows, tests often run `rustup show`, `rustup component list`, or `rustup check` through `Config::expect` to verify persisted state. Environment override tests re-enable path checks or point `PATH`/`RUSTUP_HOME` at fake directories to trigger warnings.

## Dependencies

The file depends on the rustup test harness, raw filesystem utilities, `snapbox` snapshots through `Assert`, Tokio, standard process piping, temp directories, and platform executable suffixes. It indirectly exercises installer option parsing, profile resolution, component installation, shell profile/path modification, settings migration warnings, and default linker detection.

## Integration Points

These tests integrate `rustup-init` with the mock `SimpleV2`, `UnavailableRls`, and `Unavailable` distribution scenarios. They validate that installer choices produce state consumed by normal rustup commands and that environment guards in `clitools::Config::env` can be overridden when a test needs realistic existing-tool checks.

## Risks

Interactive tests are sensitive to prompt wording, blank lines, stderr/stdout split, and default capitalization. Piped stdin must match the prompt sequence exactly, so adding or reordering prompts can break many tests. Existing PATH and linker checks are environment-dependent unless carefully isolated. Windows registry PATH modifications need guarding to avoid persistent side effects.

## Test/Build Signals

The file's snapshots are the main signal for installer UX contract changes. Additional signals include created or absent `CARGO_HOME/bin`, shell profile files, installed component status, warnings for complete profile and unavailable RLS, errors for noninstallable toolchains, and existing `rustc`/`cargo` detection behavior.

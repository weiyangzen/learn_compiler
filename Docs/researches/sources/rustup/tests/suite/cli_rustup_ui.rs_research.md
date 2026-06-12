# Research: sources/rustup/tests/suite/cli_rustup_ui.rs

## Purpose
This file provides terminal UI snapshot tests for `rustup` subcommands. It checks help output, selected command outputs with color enabled, and selected error rendering against `.term.svg` fixtures.

## Important APIs and Data Structures
- `test_help` and `test_error` run `rustup-init` while forcing `argv[0]` to `rustup` through `RUSTUP_FORCE_ARG0=rustup`, allowing tests to exercise installed-rustup CLI help without a full install.
- `CliTestContext` with `Scenario::SimpleV2`, `Scenario::None`, and archive scenarios drives behavioral UI tests that require toolchains or update states.
- `snapbox::Data` loads SVG terminal snapshots from `tests/suite/cli_rustup_ui`.
- `Command` and the rustup test harness provide process assertions, sorting, redactions, exit-code checks, and environment overrides.

## Control Flow
Static help tests call `test_help` with command paths such as `component add --help`, `override set --help`, `toolchain install --help`, `show active-toolchain --help`, and `which --help`. Error tests call `test_error` for option-only or unknown-argument cases.

Behavioral tests create fixture contexts, install or select toolchains, set `RUSTUP_TERM_COLOR=always`, and compare colored stdout/stderr snapshots for commands such as `rustup check`, `component list`, `default`, `show toolchain`, `toolchain list`, and `update`. Some outputs are sorted before comparison to avoid order instability.

## Dependencies
- `snapbox` terminal SVG fixtures under `tests/suite/cli_rustup_ui`.
- Rustup mock distribution scenarios for update/check/component output.
- Platform conditionals skip `man` help tests where the `man` command is unavailable.
- `RUSTUP_FORCE_ARG0`, `RUSTUP_TERM_COLOR`, and a controlled HOME isolate CLI rendering from user state.

## Integration Points
The file ties parser help generation, colored terminal styling, high-level rustup command behavior, and fixture-based output approval together. It complements `cli_rustup.rs`: that file validates semantics broadly, while this file protects exact styled UI rendering for representative commands.

## Risks
- SVG snapshots are intentionally brittle and will fail for wording, wrapping, style, or color changes.
- Help output driven through `rustup-init` plus `RUSTUP_FORCE_ARG0` may differ from an installed binary if entrypoint handling regresses.
- Snapshot sorting is used selectively; unsorted output changes can produce noisy failures.
- Platform-specific command availability affects coverage, especially for `man`.

## Test and Build Signals
Passing tests indicate that user-facing help, selected command summaries, and colored diagnostics match approved terminal UI. Failures are primarily UI contract signals, but behavioral tests can also expose regressions in update detection, component listing, default selection, and toolchain listing.

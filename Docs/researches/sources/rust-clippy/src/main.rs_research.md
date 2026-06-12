# Research: sources/rust-clippy/src/main.rs

## Purpose
Implementation of the `cargo-clippy` frontend binary that translates user-facing cargo subcommand arguments into a Cargo invocation using `clippy-driver` as the rustc workspace wrapper.

## Important APIs/Data Structures
Core structures are `ClippyCmd`, `show_help`, `show_version`, `process`, and `help_message`. `ClippyCmd` separates Cargo arguments from Clippy arguments and computes the sibling `clippy-driver` path.

## Control Flow
The entry point handles help/version/explain flags first, then parses args after the `cargo clippy` prefix. It maps `--fix` to `cargo fix`, passes Clippy-only args through `CLIPPY_ARGS`, sets terminal width metadata, configures `RUSTC_WORKSPACE_WRAPPER`, and waits for Cargo to exit.

## Dependencies
Depends on Cargo being available, the sibling `clippy-driver` binary, `clippy_lints::explain`, `rustc_tools_util`, `termize`, `color_print`, and rustc driver exit constants.

## Integration Points
Integrates with Cargo command execution and the driver binary. It is the user-facing command path for normal Clippy usage and provides lint explanation lookup.

## Risks
Argument partitioning is delicate: `--fix` implies `--no-deps`, `--` changes ownership of subsequent flags, and environment encoding uses the `__CLIPPY_HACKERY__` separator. Platform-specific executable suffix handling is another risk.

## Test/Build Signals
Inline tests cover `ClippyCmd` parsing behavior. Integration tests exercise command discovery, help/version behavior, and end-to-end cargo execution.

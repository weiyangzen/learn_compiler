# Research: sources/rustup/src/cli/self_update/env.sh

## Purpose

`env.sh` is the POSIX-compatible shell fragment written under Cargo home during Unix installation. When sourced, it ensures Cargo's bin directory is present in `PATH`.

## Important APIs and Data Structures

- The script uses `case ":${PATH}:"` to test for an exact path element.
- `{cargo_bin}` is a template placeholder replaced by `shell.rs` before writing.
- On a missing entry, it exports `PATH="{cargo_bin}:$PATH"`.

## Control Flow

When sourced, the script wraps `PATH` with colons to avoid partial substring matches. If the Cargo bin directory is already present, it does nothing. Otherwise it prepends Cargo bin so rustup-managed tools take precedence over system-installed Rust tools.

## Dependencies

The script depends only on POSIX shell syntax and the caller's `PATH`. It is embedded by `sources/rustup/src/cli/self_update/shell.rs` through `include_str!("env.sh")`.

## Integration Points

Unix shell setup writes this file as `CARGO_HOME/env` for POSIX-like shells. Profile files are amended to source it through shell-specific `source_string()` values, and uninstall removes those source lines through `unix.rs`.

## Risks

The placeholder must be replaced with a shell-safe Cargo bin string. The path check is string-based and does not canonicalize symlinks. Prepending PATH intentionally changes command precedence, which is needed for rustup but can surprise users with other Rust installations.

## Test and Build Signals

Signals include install tests verifying `env` file content, shell startup tests with Cargo bin already present or absent, PATH values with similar prefixes, and uninstall tests confirming profile source lines can be removed without needing to parse this file.

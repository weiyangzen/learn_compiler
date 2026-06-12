# Research: sources/rust/src/tools/miri/cargo-miri/build.rs

## Purpose

`build.rs` controls rebuild triggers and embeds version metadata for the `cargo-miri` binary.

## Important APIs and Data Structures

The important API is `rustc_tools_util::setup_version_info!()`, which generates `GIT_HASH` and `COMMIT_DATE` environment values consumed by `show_version`. It also prints `cargo:rerun-if-changed=build.rs`.

## Control Flow

At build-script execution, Cargo runs `main`, the script emits a narrow rerun directive, then invokes the version-info macro to gather repository metadata.

## Dependencies

It depends on Cargo build-script output conventions and the `rustc_tools_util` build dependency.

## Integration Points

The file integrates with `cargo-miri/src/phases.rs` version reporting through `env!("GIT_HASH")` and `env!("COMMIT_DATE")`.

## Risks

If version metadata cannot be gathered or macro behavior changes, `cargo miri --version` output may lose commit/date information. Overly broad rerun directives would cause unnecessary rebuilds.

## Test and Build Signals

Signals are successful build-script execution and meaningful `cargo-miri --version` output.

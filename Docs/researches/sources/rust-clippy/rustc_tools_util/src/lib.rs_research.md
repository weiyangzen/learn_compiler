# Research: sources/rust-clippy/rustc_tools_util/src/lib.rs

## Purpose
Utility crate for embedding and formatting version information in rustc-adjacent tools such as Clippy.

## Important APIs/Data Structures
Exports `get_version_info!`, `setup_version_info!`, `VersionInfo`, and helpers for git hash/date, compiler version, release channel, and Cargo rerun directives.

## Control Flow
Build scripts call `setup_version_info!`, which prints `cargo:rustc-env` values and git rerun inputs. Runtime/version code calls `get_version_info!` to assemble a `VersionInfo` from package metadata and optional environment values, then `Display`/`Debug` format it.

## Dependencies
Depends on `std::process::Command`, git command-line output, Cargo build-script environment, and optional rustc environment variables.

## Integration Points
Integrated by `cargo-clippy` and `clippy-driver` for `--version` output and ICE-hook version notes. It is also useful to other rustc tools that need consistent version strings.

## Risks
Git commands can fail in source distributions or detached/packed refs, so helpers return `Option` and fall back to empty metadata. Channel parsing is string-based and defaults to stable if no stronger signal is present.

## Test/Build Signals
Includes unit tests for local `VersionInfo` construction, display, and debug formatting. Build-script behavior is validated through downstream crates that invoke the macros.

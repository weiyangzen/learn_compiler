# Research: sources/rust/src/tools/tidy/src/x_version.rs

## Purpose

`x_version.rs` warns when the locally installed `x` wrapper from `src/tools/x` is older than the version declared in the repository.

## Important APIs and Data Structures

The public API is `check(root, cargo, tidy_ctx)`. `get_x_wrapper_version` uses `cargo_metadata::MetadataCommand` to read `src/tools/x/Cargo.toml`. Installed versions are parsed as `semver::Version` from `cargo install --list` output.

## Control Flow

`check` runs `cargo install --list`, scans output lines for package `x` installed from a path containing `src/tools/x`, and returns quietly if no matching install exists. If a matching installed version is found, it reads the expected version from metadata and prints an update message when installed is older. Cargo command failures become tidy errors; metadata parsing failure for expected version also becomes an error.

## Dependencies

Dependencies are `std::process::Command`, `semver`, `cargo_metadata`, `Path`, and diagnostics. It requires Cargo and assumes the `x` install-list output format.

## Integration Points

`main.rs` runs this with the repository root and parsed Cargo path. The check is developer-environment oriented rather than repository-content oriented.

## Risks

The installed-tool parser is textual and can break if Cargo changes `install --list` formatting. The check prints an update suggestion rather than reporting a failure when the installed version is stale.

## Test and Build Signals

`x test tidy` can fail if Cargo cannot be run or the expected version cannot be parsed. A stale local `x` install produces a printed warning with current and latest versions.

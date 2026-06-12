# Research: sources/rust/src/tools/rust-installer/src/combiner.rs

## Purpose

Implements the `combine` subcommand that merges multiple component installer tarballs into one combined installer package.

## Important APIs and Data Structures

The `actor!` macro defines `Combiner` command-line fields such as product/package names, manifest directory, input tarballs, overlay, work/output dirs, compression profile/formats, and deterministic mtime. `Combiner::run` is the main API.

## Control Flow

`run` prepares a clean package directory, creates a combined `components` file, extracts each input tarball using detected compression, validates `rust-installer-version`, copies each component directory into the combined package, optionally copies a non-installed overlay, generates `install.sh` through `Scripter`, and emits tarballs through `Tarballer`.

## Dependencies

Depends on `tar::Archive`, compression detection/decoding, filesystem helpers from `util`, `Scripter`, `Tarballer`, and the crate constant `RUST_INSTALLER_VERSION`.

## Integration Points

Integrated with `combine-installers.sh` and the test suite's combined installer scenarios. It preserves unpacked component packages because other platform-specific packaging paths may reuse them.

## Risks

Risks include component-name collisions, partial work directories after failures, invalid compression extensions, version mismatches, and blindly trusting component manifests from input tarballs after version validation.

## Test and Build Signals

Signals include `combine_installers`, `combine_three_installers`, overlay, bulk-dir, separate-uninstall, and compression-format tests in `test.sh`, plus checking output archive names and combined component lists.

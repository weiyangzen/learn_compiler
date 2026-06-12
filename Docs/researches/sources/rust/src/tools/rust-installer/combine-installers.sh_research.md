# Research: sources/rust/src/tools/rust-installer/combine-installers.sh

## Purpose

Shell wrapper for the `rust-installer combine` subcommand. It lets bootstrap or developers combine component installer tarballs without manually locating the crate manifest.

## Important APIs and Data Structures

The file defines `abs_path`, sets `RUSTC_BOOTSTRAP=1`, computes `src_dir`, and invokes `$CARGO run --manifest-path="$src_dir/Cargo.toml" -- combine "$@"`.

## Control Flow

Execution normalizes the wrapper directory with `CDPATH` disabled, exports `RUSTC_BOOTSTRAP` so Cargo can read Rust-tree manifests that use unstable features, then forwards all arguments to the Rust CLI.

## Dependencies

Depends on Bash, `$CARGO`, Cargo, and the `rust-installer` crate manifest. It also depends on shell-safe argument forwarding through `"$@"`.

## Integration Points

Integrates with `src/combiner.rs` and the installer test suite's combined-installer cases. It is the stable script-level entry point for packaging workflows.

## Risks

Risks are missing `$CARGO`, platform assumptions from `#!/bin/bash`, and inherited environment effects. Path normalization is intentionally defensive against `CDPATH` but still assumes the script location is readable.

## Test and Build Signals

Signals include invoking it with `--help` or test inputs from `test.sh`; successful runs create a combined work directory and `.tar.gz`/`.tar.xz` outputs as configured.

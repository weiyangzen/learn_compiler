# Research: sources/rust/src/tools/rust-installer/gen-installer.sh

## Purpose

Shell wrapper for the `rust-installer generate` subcommand, which creates a component installer image plus compressed tarballs.

## Important APIs and Data Structures

Defines `abs_path`, exports `RUSTC_BOOTSTRAP=1`, computes `src_dir`, and invokes `$CARGO run --manifest-path="$src_dir/Cargo.toml" -- generate "$@"`.

## Control Flow

Execution is a thin path-normalization and environment setup layer before all meaningful generation work occurs in `src/generator.rs`.

## Dependencies

Depends on Bash, `$CARGO`, Cargo, the Rust installer crate, and the image/work/output directories passed by callers.

## Integration Points

It is the main shell entry point used throughout `test.sh` and by build automation that packages a single Rust component.

## Risks

Risks are missing `$CARGO`, unset or unsuitable `TMP_DIR`/paths in calling scripts, and argument validation only happening after the Rust binary starts.

## Test and Build Signals

Signals include the many `test.sh` cases that call this wrapper, creation of `workdir/<package>/install.sh`, component manifests, and configured compressed archives.

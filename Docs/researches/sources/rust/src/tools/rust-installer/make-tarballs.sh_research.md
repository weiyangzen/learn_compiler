# Research: sources/rust/src/tools/rust-installer/make-tarballs.sh

## Purpose

Shell wrapper for the `rust-installer tarball` subcommand, used to create compressed tarballs from an existing input directory.

## Important APIs and Data Structures

Defines `abs_path`, computes `src_dir`, and runs `cargo run --manifest-path="$src_dir/Cargo.toml" -- tarball "$@"` after enabling strict shell options.

## Control Flow

The wrapper resolves its own directory and forwards all arguments to the Rust tarballer, where input, output, compression profile, and formats are parsed.

## Dependencies

Depends on `/bin/sh`, Cargo, and `src/tarballer.rs`. It does not export `RUSTC_BOOTSTRAP`, unlike generate/combine wrappers.

## Integration Points

Integrated with test cases for compression-format selection and with packaging flows that need archive creation independent of installer generation.

## Risks

Risks are minimal but include shell portability, missing Cargo, and mismatches between wrapper subcommand name and Rust CLI enum variants.

## Test and Build Signals

Signals are `test.sh` tarball compression-format cases and direct runs that produce only the selected `.tar.gz` or `.tar.xz` outputs.

# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/cli.rs

## Purpose

`common/cli.rs` defines the command-line interface and normalized CLI options for the intrinsic-test generator.

## Important APIs/Data Structures

Important structures are `Cli` with Clap derive fields `input`, `skip`, `target`, and `sample_percentage`, and `ProcessedCli` with resolved filename, target, skip list, and sample percentage.

## Control Flow

`ProcessedCli::new` moves the input path and target out of `Cli`, reads an optional skip file, trims lines, drops lines containing `#`, collects skipped intrinsic names, and stores the sampling percentage.

## Dependencies

Dependencies are `clap::Parser`, `PathBuf`, and `itertools::collect_vec`.

## Integration Points

It integrates with `main.rs`, which parses `Cli`, constructs `ProcessedCli`, and passes it to the selected architecture test implementation.

## Risks

Risks include simple comment filtering that discards any line containing `#`, no validation of sample percentage range beyond `u8`, and panics on unreadable skip files.

## Test/Build Signals

Build/test signals are Clap derive compilation and successful runs with required `--target`, optional `--skip`, and input metadata paths.

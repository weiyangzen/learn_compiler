# Research: sources/rust/src/tools/rustdoc-gui-test/src/config.rs

## Purpose

Parses and stores command-line configuration for the rustdoc GUI test runner.

## Important APIs and Data Structures

The central data structure is `Config`, containing paths for nodejs, yarn, Rust source, output directory, initial cargo, rustc, rustdoc, plus jobs, extra browser test args, selected `.goml` files, and verbosity. `Config::from_args` is the main API.

## Control Flow

`from_args` builds a `getopts::Options` parser, handles help, parses required and optional flags, explicitly errors when nodejs or yarn are missing, reads `RUSTC` and `RUSTDOC` from the environment, and returns a populated config.

## Dependencies

Depends on `getopts`, `std::env`, and `PathBuf`. Required values are passed by command line, while rust compiler paths come from environment variables.

## Integration Points

Integrated by `src/main.rs`, which wraps the returned config in `Arc` and uses every field to build documentation and invoke browser-ui-test.

## Risks

Risks include `unwrap` panics for required options or missing environment variables, help exiting with status 1, and treating `--test-arg` values as `PathBuf` even though they are command flags.

## Test and Build Signals

Signals are CLI help output, missing-node/yarn diagnostics, and a full GUI test run that proves all required fields were parsed correctly.

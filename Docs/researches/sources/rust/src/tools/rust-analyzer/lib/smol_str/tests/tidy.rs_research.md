# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/tests/tidy.rs

## Purpose
Provides a formatting tidy test for the `smol_str` crate.

## Important APIs/data structures
`project_root` locates `CARGO_MANIFEST_DIR`. `run` executes simple whitespace-split commands in a specified directory and returns `Result<(), ()>`. `check_code_formatting` verifies rustfmt availability and then runs `cargo +stable fmt -- --check`.

## Control flow
The test first probes `rustfmt +stable --version`; if unavailable, it panics with installation guidance. It then runs formatting check and panics if files are not formatted.

## Dependencies
Uses `std::env`, `std::path`, `std::process::Command`, and stable Rust toolchain components. The test is disabled under Miri.

## Integration points
Runs as part of the crate test suite and enforces repository formatting policy for `smol_str`.

## Risks
Command parsing is simple whitespace splitting and unsuitable for quoted arguments, though current commands do not need quoting. The test depends on rustup/stable toolchain availability in the environment.

## Test/build signals
`cargo test` runs this test outside Miri. Failure means either formatting drift or missing stable rustfmt.

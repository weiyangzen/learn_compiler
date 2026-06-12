# Research: sources/rust-clippy/clippy_dev/src/dogfood.rs

## Purpose
This file runs Clippy's dogfood test through the `cargo dev dogfood` command, optionally forwarding rustfix and VCS-safety flags.

## Important APIs/data structures
The only public API is `dogfood(fix, allow_dirty, allow_staged, allow_no_vcs)`. It uses `cargo_cmd` to honor the configured Cargo executable, `run_exit_on_err` to propagate test exit status, and `itertools::Itertools::join` to construct an environment variable payload.

## Control flow
The function builds `cargo test --test dogfood --features internal -- dogfood_clippy --nocapture`, computes a whitespace-separated `__CLIPPY_DOGFOOD_ARGS` from enabled flags, and runs the command. Empty flag strings are filtered before joining.

## Dependencies
It depends on the dogfood integration test target, the `internal` feature, Cargo, and the dogfood test reading `__CLIPPY_DOGFOOD_ARGS`.

## Integration points
`main.rs` dispatches the `Dogfood` CLI subcommand here. The test harness receives the flags through the environment rather than command-line arguments to Cargo.

## Risks
Flag validity is handled by CLI constraints in `main.rs`, not here. Failures exit the process, so callers cannot recover.

## Test/build signals
The main signal is the exit status of `cargo test --test dogfood`. A passing run means Clippy can lint itself under the selected options.

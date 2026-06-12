# Research: sources/rust/src/tools/clippy/clippy_dev/src/dogfood.rs

## Purpose

`dogfood.rs` implements the `cargo dev dogfood` command. It runs Clippy's dogfood test against Clippy itself, optionally forwarding fix-related flags.

## Important APIs and Data Structures

The single public API is `dogfood(fix, allow_dirty, allow_staged, allow_no_vcs)`. It uses `cargo_cmd`, `run_exit_on_err`, and `itertools::Itertools` to construct the `__CLIPPY_DOGFOOD_ARGS` environment variable.

## Control Flow

The function builds a `cargo test --test dogfood --features internal -- dogfood_clippy --nocapture` command. It joins enabled fix flags into `__CLIPPY_DOGFOOD_ARGS` and exits on command failure.

## Dependencies

It depends on the dev tool utility module, Cargo, the top-level dogfood test target, and the `internal` feature of Clippy.

## Integration Points

`main.rs` dispatches the `Dogfood` subcommand here. CI and developers use dogfood as a high-value self-check that Clippy can lint its own code.

## Risks

Fix mode can modify the working tree, so command-line flags gate dirty/staged/no-VCS behavior. Test failures abort through the shared command runner.

## Test and Build Signals

Signals include successful `cargo dev dogfood`, dogfood test passing with and without fix flags, and expected propagation of `__CLIPPY_DOGFOOD_ARGS`.

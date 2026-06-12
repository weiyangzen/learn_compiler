# Research: sources/rust-clippy/clippy_dev/src/fmt.rs

## Purpose
This file powers `cargo dev fmt`. It formats Clippy-specific generated regions, sorts configuration and symbol declarations, sorts lint declarations and lint-pass macros, then runs rustfmt across Rust sources.

## Important APIs/data structures
The public entry point is `run(UpdateMode)`. `Error` reports IO, parse, and check failures. `ClippyConf` represents a parsed `define_Conf!` field. Private helpers include `fmt_conf`, `fmt_syms`, `run_rustfmt`, and `offset_to_line`.

## Control flow
`run` first sorts `clippy_utils/src/sym.rs`, parses and rewrites `clippy_config/src/conf.rs`, parses lint declarations with `new_parse_cx`, groups lint ranges by file, regenerates sorted regions through `gen_sorted_lints_file`, then invokes rustfmt in parallel batches. In check mode, any changed generated text or rustfmt failure exits with an error.

## Dependencies
The implementation depends on `rustc_lexer` tokenization, `generate::gen_sorted_lints_file`, parser data from `parse.rs`, and utility batching/process helpers.

## Integration points
It updates Clippy config, symbol, lint declaration, and lint-pass formatting. `main.rs` exposes it as `Fmt { check }`.

## Risks
`fmt_conf` is a hand-rolled state machine over Rust tokens and can fail on unexpected macro shape. `run_rustfmt` exits the process on failure.

## Test/build signals
`cargo dev fmt --check` is the CI-style signal. Normal mode should leave generated regions sorted and rustfmt-clean.

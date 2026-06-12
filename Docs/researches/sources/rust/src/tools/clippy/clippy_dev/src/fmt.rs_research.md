# Research: sources/rust/src/tools/clippy/clippy_dev/src/fmt.rs

## Purpose

`fmt.rs` implements `cargo dev fmt`, a Clippy-specific formatter that sorts generated lint/config regions and then runs rustfmt across Rust files. It supports both update and check modes.

## Important APIs and Data Structures

Important items include `Error`, `ClippyConf`, `fmt_conf`, `fmt_syms`, `run_rustfmt`, and public `run`. It uses `UpdateMode`, `FileUpdater`, `UpdateStatus`, `gen_sorted_lints_file`, parser data from `new_parse_cx`, and `rustc_lexer` tokenization.

## Control Flow

`run` first sorts `clippy_utils/src/sym.rs`, formats the `define_Conf!` block in `clippy_config/src/conf.rs`, parses lint declarations, rewrites lint source files with sorted declarations and pass macros, and finally invokes rustfmt in parallel batches over all `.rs` files outside dot and target directories.

## Dependencies

The module depends on rustc lexer tokens, filesystem IO, process management, rustup to locate rustfmt, Clippy dev parsing/generation utilities, `itertools`, and the repository's expected file markers.

## Integration Points

`main.rs` dispatches the `Fmt` command here, and `clippy_dev.yml` runs `cargo dev fmt --check`. It keeps generated lint lists and config entries stable for review and CI.

## Risks

The state machine in `fmt_conf` depends on the exact macro layout in `conf.rs`. The file includes duplicated `UpdateStatus::Changed` text in `fmt_syms`, which is a maintenance risk and may indicate accidental source duplication. Rustfmt path discovery depends on rustup.

## Test and Build Signals

Signals include `cargo dev fmt --check` passing, no unexpected diffs after `cargo dev fmt`, successful rustfmt execution for all collected Rust files, and stable sorted config/lint regions.

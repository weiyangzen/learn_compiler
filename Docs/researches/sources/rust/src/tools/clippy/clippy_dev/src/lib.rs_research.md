# Research: sources/rust/src/tools/clippy/clippy_dev/src/lib.rs

## Purpose

`lib.rs` is the library entry point for Clippy developer tooling. It enables required unstable/rustc-private features, declares public command modules, private support modules, and re-exports shared parser and utility APIs.

## Important APIs and Data Structures

Public modules include `dogfood`, `edit_lints`, `fmt`, `lint`, `new_lint`, `release`, `serve`, `setup`, and `sync`. Private modules are `generate`, `parse`, and `utils`. Re-exports include `ParseCx`, `new_parse_cx`, `ClippyInfo`, and `UpdateMode`.

## Control Flow

Compilation begins here for both the `clippy_dev` binary and tests. The binary imports command modules and dispatches through `main.rs`, while internal modules share parsing/generation utilities.

## Dependencies

It depends on rustc-private crates `rustc_arena`, `rustc_data_structures`, `rustc_driver`, and `rustc_lexer`, plus crate-level unstable features for exit statuses, OS string slicing/truncation, ranges, patterns, and rustc-private linking.

## Integration Points

The module graph supports every `cargo dev` command. Public re-exports are used by `main.rs` and can be used by tests or auxiliary tooling inside the crate.

## Risks

Module declarations determine which source files compile; stale files outside this graph may not be active. Rustc-private and unstable feature use ties the tool to the repository's nightly/in-tree compiler.

## Test and Build Signals

Signals include `cargo build` and `cargo test` in `clippy_dev`, successful command dispatch from the binary, and no missing private rustc crate linkage.

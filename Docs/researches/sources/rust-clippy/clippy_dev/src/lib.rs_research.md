# Research: sources/rust-clippy/clippy_dev/src/lib.rs

## Purpose
This is the crate root for `clippy_dev`. It enables required nightly features, links rustc-private crates, exposes command modules, and re-exports shared parser and update-mode types for the CLI binary.

## Important APIs/data structures
It declares public modules `dogfood`, `edit_lints`, `fmt`, `lint`, `new_lint`, `release`, `serve`, `setup`, and `sync`; private modules `generate`, `parse`, and `utils`; and public re-exports `ParseCx`, `new_parse_cx`, `ClippyInfo`, and `UpdateMode`.

## Control flow
There is no runtime control flow. Compilation wires the crate's module graph and feature gates.

## Dependencies
The crate depends on rustc internals through `rustc_arena`, `rustc_data_structures`, `rustc_driver`, and `rustc_lexer`, plus nightly features such as `rustc_private`, `os_str_slice`, and `new_range`.

## Integration points
`main.rs` imports the public modules and re-exports from here. Private modules support command implementations without becoming CLI-facing API.

## Risks
Nightly and rustc-private feature use makes the crate tightly coupled to the pinned toolchain. Module export choices also make older files not listed here unreachable from normal builds.

## Test/build signals
Successful compilation of `clippy_dev` against the pinned rust toolchain is the primary signal. Warnings are elevated for Rust idioms and unused lifetime/qualification issues.

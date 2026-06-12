# Research: sources/rust/tests/run-make/export-executable-symbols/main.rs

## Purpose
This Rust binary entry point belongs to the `export-executable-symbols` run-make test and supplies Rust code used to exercise the export executable symbols behavior under the local rmake script. The file has 8 lines and exports stable symbol names. Initial content cues: `fn main() {}`; `#[no_mangle]`; `pub fn exported_symbol() -> i8 {`

## Important APIs/Data Structures
- function `main`
- function `exported_symbol`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- attribute `#[no_mangle]`

## Integration Points
Listed sibling integration files: `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.

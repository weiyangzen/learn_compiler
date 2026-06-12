# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen.rs

## Purpose
This file is the shared coordinator and utility layer for rust-analyzer code generation tasks.

## Important APIs/Data Structures
`flags::Codegen::run` dispatches to grammar, assists doctests, parser inline tests, feature docs, diagnostics docs, or lint definitions. `CommentBlock` extracts structured comment blocks. `Location` formats source links. Helpers include `reformat`, `add_preamble`, `ensure_file_contents`, and `normalize_newlines`.

## Control Flow
`run` selects a generator based on `CodegenType`. `CommentBlock::extract` filters tagged plain comments and rejects doc-comment tags. `reformat` runs stable rustfmt with the project config. `ensure_file_contents` either validates generated output in check mode or writes updated files and reports the change.

## Dependencies
It depends on `xshell`, `std::fs`, `std::path`, `std::fmt`, crate flags, and `project_root`. Submodules implement specific generators.

## Integration Points
All listed codegen submodules use these helpers. CI can use `cargo xtask codegen --check` to ensure generated files are current.

## Risks
`reformat` depends on rustup or a matching rustfmt being available. `ensure_file_contents` panics in check mode, which is desired for CI but must be understood by callers. Comment parsing is convention-based and can panic on malformed tags.

## Test/Build Signals
`cargo test -p xtask` runs generator tests that call `generate(true)`. `cargo xtask codegen --check` is the broader integration signal.

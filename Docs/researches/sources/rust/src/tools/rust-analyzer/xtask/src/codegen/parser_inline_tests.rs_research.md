# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/parser_inline_tests.rs

## Purpose
This generator extracts inline parser tests from grammar source comments and writes test data plus a generated runner module.

## Important APIs/Data Structures
`Test` stores name, text, kind, and optional edition. `TestKind` distinguishes ok and err cases. `Tests` groups maps of ok and err tests.

## Control Flow
`generate` scans parser grammar sources, installs ok and err test files under `crates/parser/test_data/parser/inline`, touches `src/tests.rs` if files changed, and writes `test_data/generated/runner.rs`. `collect_tests` recognizes comment blocks starting with `test ` or `test_err ` and optional edition suffixes. `install_tests` rejects deleted tests and uses `ensure_file_contents`.

## Dependencies
It depends on shared `CommentBlock`, `ensure_file_contents`, `reformat`, `util::list_rust_files`, `quote`, `itertools`, filesystem APIs, and `anyhow`.

## Integration Points
Parser developers can place small tests near grammar code; this generator materializes them into normal parser test data and runner functions.

## Risks
Deleting an inline test without deleting its materialized file panics. Names must be unique within ok/err maps. The parser for the first comment line is convention-based.

## Test/Build Signals
The inline test calls `generate(true)`. `cargo test -p xtask` and `cargo xtask codegen parser-tests --check` validate generated test data and runner output.

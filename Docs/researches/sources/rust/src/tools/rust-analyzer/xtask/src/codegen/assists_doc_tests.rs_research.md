# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/assists_doc_tests.rs

## Purpose
This generator extracts assist documentation examples and turns them into generated doctests and a release-time assists manual.

## Important APIs/Data Structures
`Assist` stores an id, source `Location`, and example `Section`s. `Section` stores docs, before code, and after code. Helpers `hide_hash_comments` and `reveal_hash_comments` convert hidden doctest comments.

## Control Flow
`generate` collects assists from `crates/ide-assists/src/handlers`, writes generated Rust tests to `crates/ide-assists/src/tests/generated.rs`, and, unless in check mode, writes `docs/book/src/assists_generated.md`. `Assist::collect` parses `Assist:` comment blocks, validates ids and prose, and extracts fenced before/after examples.

## Dependencies
It depends on shared codegen helpers, `stdx::format_to_acc`, `util::list_rust_files`, filesystem I/O, and formatting traits.

## Integration Points
The generated tests call `check_doc_test`, tying documentation examples directly to assist behavior. Release docs are derived from the same source comments.

## Risks
The parser assumes a strict comment structure with fenced blocks and a `->` separator. Invalid docs panic during codegen. Unicode marker replacement is used for display in generated docs.

## Test/Build Signals
The inline `test` calls `generate(true)`. `cargo test -p xtask` and `cargo xtask codegen assists-doc-tests --check` validate the generated test file.

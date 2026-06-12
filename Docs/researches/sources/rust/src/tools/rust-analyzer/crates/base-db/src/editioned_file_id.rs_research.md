# Research: sources/rust/src/tools/rust-analyzer/crates/base-db/src/editioned_file_id.rs

## Purpose
This file defines `EditionedFileId`, a salsa-interned wrapper around `span::EditionedFileId`. It lets queries refer to a file together with the Rust edition used to parse it.

## Important APIs/Data Structures
`EditionedFileId` stores one `field: span::EditionedFileId`. Public constructors and accessors include `new`, `current_edition`, `file_id`, `span_file_id`, `unpack`, and `edition`. Behavioral APIs are `parse` and `parse_errors`.

## Control Flow
`parse` defines an inner tracked salsa query with LRU capacity 128. It unpacks the file and edition, reads text from `SourceDatabase::file_text`, and parses with `ast::SourceFile::parse`. `parse_errors` is a firewall query returning `None` for no errors and a borrowed slice for existing syntax errors.

## Dependencies
The file depends on salsa interned/tracked queries, `SourceDatabase`, `span::Edition`, `vfs::FileId`, and `syntax` AST parsing/error types.

## Integration Points
`Crate::root_file_id` in `input.rs` creates `EditionedFileId` values for crate roots. Parser consumers can use this wrapper to cache parse results separately by edition even for the same physical file.

## Risks
The commented tracked `impl` notes a salsa bug, so the implementation uses nested tracked functions instead. Incorrect edition selection changes parsing behavior. The parse LRU capacity affects memory and recomputation tradeoffs.

## Test/Build Signals
Direct tests are absent here. Build signals include `cargo check -p base-db`; behavioral signals come from syntax parsing tests and analyzer tests that inspect edition-sensitive parsing.

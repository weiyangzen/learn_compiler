# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/symbols.rs

## Purpose
This file implements the `symbols` CLI command, which reads Rust code from stdin and prints file-structure symbols.

## Important APIs/Data Structures
`flags::Symbols::run` creates a single-file `Analysis` and calls `file_structure` with `FileStructureConfig { exclude_locals: false }`.

## Control Flow
The command reads stdin, creates a current-directory-rooted single-file analysis, obtains file structure including local symbols, prints each structure item with debug formatting, and exits.

## Dependencies
It depends on `ide::Analysis`, `FileStructureConfig`, `ide_db::base_db::AbsPathBuf`, `triomphe::Arc`, and the shared stdin helper.

## Integration Points
This is a simple command-line facade over the IDE document-symbol/file-structure feature, configured to include locals unlike the default editor setting.

## Risks
The command unwraps file-structure results and does not load project context. Output is debug-format text, not a stable structured format.

## Test/Build Signals
There are no local tests. Runtime output is one debug-formatted file-structure item per line.

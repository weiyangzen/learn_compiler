# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/parse.rs

## Purpose
This file implements the `parse` CLI command, which reads Rust code from stdin and prints either a debug syntax tree or a JSON tree with source positions.

## Important APIs/Data Structures
`JsonNode` serializes syntax node/token kind, type, start/end positions, optional text, and optional children. `pos` converts text offsets to `[offset, line, col]`. `node_to_json` recursively converts `SyntaxNode`/`SyntaxToken` values into `JsonNode`.

## Control Flow
`flags::Parse::run` reads stdin, builds a `LineIndex`, parses a `SourceFile` with `Edition::CURRENT`, and prints either JSON or debug syntax unless `--no-dump` is set. It intentionally `mem::forget`s the parsed file at the end.

## Dependencies
It depends on `syntax`, `ide::Edition`, `ide_db::line_index::LineIndex`, `serde`, `serde_json`, and the shared stdin helper.

## Integration Points
This command provides a direct parser/syntax-tree inspection interface for tools and developers without loading a workspace.

## Risks
JSON output recursively includes every token and node, so large stdin can produce very large output. `mem::forget(file)` intentionally leaks the parsed tree, likely to avoid destructor costs in short-lived CLI usage.

## Test/Build Signals
The local unit test verifies JSON output includes a source file node, token text, and starting position for `fn main() {}`.

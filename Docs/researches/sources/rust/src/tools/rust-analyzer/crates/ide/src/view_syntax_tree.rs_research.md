# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/view_syntax_tree.rs

## Purpose
This module serializes a file's syntax tree into a JSON-like string for the IDE syntax tree view. It also detects Rust source code embedded in string literals and nests parsed syntax trees for valid embedded Rust snippets.

## Important APIs and Data Structures
The entry point is `view_syntax_tree(db, file_id) -> String`. `syntax_node_to_json` walks syntax nodes and tokens. `TextPosition` formats offsets as `[offset,line,col]`. `SyntaxTreeCtx` carries the line index and optional in-string mapping context. `InStringCtx` stores the string-content offset and `$0` marker positions used to map embedded parse ranges back to the outer file.

## Control Flow
The entry point parses the file and builds a line index. `syntax_node_to_json` performs a preorder traversal with tokens, emitting node and token objects with kind and ranges. For string tokens, `parse_rust_string` extracts string value, removes `$0` markers, parses the result as Rust, rejects parse errors or empty parse trees, and recursively serializes the embedded syntax tree with adjusted outer and inner ranges.

## Dependencies
The module depends on HIR `Semantics` for edition-aware parsing, IDE line index APIs, `syntax` tree walking and string AST support, `span` text ranges, `stdx::format_to`, and `triomphe::Arc` for the shared line index.

## Integration Points
The IDE view consumes the serialized string for the `Rust Syntax Tree` panel. Embedded Rust parsing is useful for fixtures and macro/test strings where `$0` cursor markers occur inside string content. The line-index mapping connects syntax data to editor positions.

## Risks
The output is hand-built JSON-like text rather than structured serialization, so escaping assumptions depend on emitted fields being controlled. Embedded string parsing only succeeds for syntactically valid Rust values and may skip useful invalid snippets. Range mapping through `$0` marker removal is subtle and can be off by marker positions or raw-string quote offsets.

## Test/Build Signals
Local expect tests cover basic syntax output and embedded Rust inside ordinary and raw strings, including `$0` markers. Snapshot diffs are the primary signal for traversal, range, and embedded mapping changes.

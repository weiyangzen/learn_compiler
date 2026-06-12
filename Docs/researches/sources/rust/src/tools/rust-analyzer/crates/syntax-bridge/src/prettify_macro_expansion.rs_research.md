# Research: sources/rust/src/tools/rust-analyzer/crates/syntax-bridge/src/prettify_macro_expansion.rs

## Purpose
This file implements a deprecated internal formatter for macro-expanded syntax nodes. It inserts whitespace and indentation into otherwise compact expanded syntax and optionally replaces `$crate` identifiers.

## Important APIs/Data Structures
`PrettifyWsKind` describes pending whitespace insertions as `Space`, `Indent(usize)`, or `Newline`. The public `prettify_macro_expansion` function accepts a `SyntaxNode`, a `$crate` replacement callback, and an inspection callback for the planned whitespace edits.

The function uses `SyntaxEditor` positions before and after tokens or nodes. Tests use `expect-test` fixtures to validate specific formatting behavior after removing existing trivia.

## Control Flow
The formatter walks the tree with `preorder_with_tokens`. On node leave events, it inserts newlines after attributes and selected item-like or block-like nodes. On token enter events, it tracks the previous token kind, looks ahead to the next token, and queues spaces/newlines/indentation around text tokens, braces, keywords, semicolons, assignment-like operators, arrows, colons, and `macro_rules!`.

After collecting edits, it calls `inspect_mods`, applies all whitespace insertions through `SyntaxEditor`, applies queued `$crate` token replacements, deletes trailing whitespace if present, and returns the edited root.

## Dependencies
The implementation depends on `syntax` node/token traversal, `SyntaxKind`, token macros `T!`, `WalkEvent`, and `syntax_editor::{Position, SyntaxEditor}`. Tests depend on `expect-test`, `stdx::trim_indent`, `span::Edition`, and syntax AST parsing.

## Integration Points
The file is exported because macro-by-example tests need it without depending on `hir-expand`. The documentation says production-like use should prefer `hir_expand::prettify_macro_expansion`, which handles `$crate` more completely.

## Risks
This is an ad hoc formatter rather than a full Rust formatter, so output is intentionally incomplete and sometimes compact around operators and commas. The `$crate` logic only replaces `IDENT` tokens whose text is exactly `$crate`. Because edits are inserted independently, new syntax forms can need new spacing cases to avoid unreadable output.

## Test/Build Signals
Inline tests cover macro bodies, curly indentation, patterns, attributes, items, expressions, and match arms. Passing these tests is the main local signal that formatting heuristics still match expected macro-expanded output.

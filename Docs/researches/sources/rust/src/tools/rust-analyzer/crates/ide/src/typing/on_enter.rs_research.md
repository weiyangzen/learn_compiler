# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/typing/on_enter.rs

## Purpose
This submodule implements the `Enter` key assist for comment continuation and single-line brace block indentation. It is separate from character typing assists because clients usually bind it to an explicit command rather than LSP format-on-type triggers.

## Important APIs and Data Structures
`on_enter` is the entry point and returns an optional `TextEdit`. Key helpers are `on_enter_in_comment`, `on_enter_in_braces`, `brace_contents_on_same_line`, `followed_by_comment`, and `node_indent`. The implementation uses `ast::Comment`, `SyntaxToken`, `TextRange`, `TextSize`, `SmolStr`, and `IndentLevel`.

## Control Flow
The entry point parses the current-edition file, chooses the left-biased token at the cursor, and first tries line-comment continuation. Block comments are ignored. For line comments, the assist preserves the comment prefix, computes indentation from preceding whitespace, optionally removes trailing whitespace, and inserts a newline plus `$0` cursor marker. If the token is `{` and the cursor is immediately after it, the brace path finds matching same-line content and replaces the interior with an indented multiline form.

## Dependencies
The module depends on `ide_db` for file positions and editioned parsing, `syntax` for token/AST inspection, and `ide_db::text_edit::TextEdit` for output. Test code uses `fixture::position` and applies the resulting edit to the analysis file text.

## Integration Points
The `$0` marker in edits is consumed by the client-side snippet/edit application path. The feature is advertised to users as a command in editor integrations. It complements, but does not share dispatch with, `typing.rs` trigger-character assists.

## Risks
Single-line `//` behavior intentionally avoids continuing ordinary comments at end of line unless a trailing space or following comment indicates intent. That heuristic is user-visible and easy to regress. Brace formatting only works when the matching right brace and all contents stay on one line; nested braces are tracked, but newlines disable the assist. Indentation depends on whitespace token layout at the comment/token boundary.

## Test/Build Signals
The local tests cover doc comments, regular comments, no-op cases, trailing-space trimming, and block indentation. Build failures generally indicate syntax token or AST API changes. The coverage marker `indent_block_contents` also signals expected execution in relevant tests.

# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/matching_brace.rs

## Purpose

`matching_brace.rs` implements the IDE "find matching brace" feature. Given a parsed `SourceFile` and cursor offset, it returns the offset of the matching delimiter when the cursor is on or inside a syntactic brace pair.

## Important APIs/data structures

- `matching_brace(file: &SourceFile, offset: TextSize) -> Option<TextSize>` is the production entry point.
- `BRACES` lists delimiter kinds in adjacent pairs: `{}`, `[]`, `()`, `<>`, and `||`.
- `syntax::SourceFile`, `SyntaxKind`, `TextSize`, and `ast::ParamList` are the main syntax-level types.
- `cov_mark::hit!(pipes_not_braces)` records the special case where `|` is a pattern/operator token rather than closure parameter delimiter.

## Control flow

The function first examines tokens at the offset and chooses the last token that appears in `BRACES`. If a brace token is found, it gets the parent node, rejects `|` tokens unless the parent can cast to `ast::ParamList`, computes the paired kind by XORing the brace index with `1`, and searches sibling tokens under the same parent for the other delimiter.

If the cursor is not directly on a brace, it walks ancestors from the nearby token and returns the last brace token found among an ancestor's direct children. This supports jumping from inside an expression or item to a surrounding closing delimiter.

## Dependencies

- `syntax` supplies parsed token streams, AST casts, and token kind macros.
- `test_utils` and `expect`-style assertions are used only in tests.
- The feature intentionally depends on parser structure rather than plain character scanning, which lets it distinguish generic angle brackets and closure pipes from unrelated operators.

## Integration points

This function is called by the IDE analysis layer for editor commands such as "rust-analyzer: Find matching brace." It consumes an already parsed file and returns only an offset, leaving cursor placement and client response construction to callers.

## Risks

- The paired-token search only scans direct children of the parent node; malformed syntax or unusual parser recovery may produce surprising results.
- Pipe handling is intentionally narrow and only treats `|` as a brace in parameter-list contexts.
- The fallback "inside node" path returns the last brace among ancestor children, which is useful for common navigation but may not always match user expectations in nested or incomplete code.

## Test/build signals

The in-file test covers structs, closures, nested parentheses, cursor positions inside expressions and keywords, and the non-brace pipe case in match patterns. Validation is available through the `matching_brace::tests::test_matching_brace` unit test in the `ide` crate.

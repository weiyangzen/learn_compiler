# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/parsing/reparsing.rs

## Purpose
Implements incremental reparsing for edits by replacing a single token when safe or reparsing a nearest balanced reparsable block.

## Important APIs/data structures
`incremental_reparse` returns a new green root, merged errors, and the old reparsed range. Helpers include `reparse_token`, `reparse_block`, `get_text_after_edit`, `find_reparsable_node`, `is_balanced`, `is_contextual_kw`, and `merge_errors`.

## Control flow
Token reparsing is attempted first for whitespace, comments, identifiers, and string-like tokens. The edited token must keep kind, avoid contextual keywords, and not merge with the next character. If that fails, block reparsing finds a `parser::Reparser`, edits that node text, checks balanced braces, parses the fragment, replaces the old node, and remaps errors.

## Dependencies
Uses `parser::Edition`, `parser::Reparser`, `parser::LexedStr`, syntax kinds, rowan green token/node replacement, and `parsing::build_tree`.

## Integration points
Called by `Parse<SourceFile>::incremental_reparse`. The `reparse/fuzz-failures` corpus and local tests compare incremental output against full parsing.

## Risks
Whitespace/comment newline removal can change surrounding tokenization and is rejected. Error range arithmetic is sensitive to underflow. Dependent validation errors are not represented during incremental merging.

## Test/build signals
In-file tests assert reparsed fragment length and equality with full parse syntax/errors. `reparse_fuzz_tests` run regression data through `fuzz::CheckReparse`.

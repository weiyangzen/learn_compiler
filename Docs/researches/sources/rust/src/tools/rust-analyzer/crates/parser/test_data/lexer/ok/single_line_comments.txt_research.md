# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/single_line_comments.txt

## Purpose
Lexer fixture for successful tokenization of `single line comments`. It records source input or expected token text used to validate `LexedStr::new` and literal/comment/frontmatter handling.

## Important APIs/Data Structures
No Rust API is exported; the important data is the fixture content itself and its basename topic `single line comments`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/single_line_comments.rs` source fixture.

## Control Flow
`tests.rs::lex_ok` or `tests.rs::lex_err` discovers the `.rs` fixture, calls `lex`, and compares rendered token/error lines with the expected file. Sample content:

```text
SHEBANG "#!/usr/bin/env bash"
WHITESPACE "\n"
COMMENT "// hello"
WHITESPACE "\n"
COMMENT "//! World"
WHITESPACE "\n"
COMMENT "//!! Inner line doc"
WHITESPACE "\n"
COMMENT "/// Outer line doc"
WHITESPACE "\n"
COMMENT "//// Just a comment"
WHITESPACE "\n\n"
COMMENT "//"
WHITESPACE "\n"
COMMENT "//!"
WHITESPACE "\n"
COMMENT "//!!"
WHITESPACE "\n"
COMMENT "///"
WHITESPACE "\n"
COMMENT "////"
WHITESPACE "\n"
```

## Dependencies
`LexedStr`, `rustc_lexer`, `rustc_literal_escaper`, `Edition` inference from optional `//@ edition:` comments, and `expect_file!` snapshots.

## Integration Points
Feeds the parser crate lexer regression suite. The resulting token stream is also the same representation later converted by `shortcuts::to_input` for parser tests.

## Risks
Small lexer diagnostic wording, token splitting, edition behavior, or literal escape validation changes will alter this fixture's expected output. For `.txt` files, staleness against the sibling `.rs` input is the main risk.

## Test/Build Signals
Run the parser crate lexer tests; this fixture is expected to lex without lexer errors and match `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/single_line_comments.rs` source fixture.

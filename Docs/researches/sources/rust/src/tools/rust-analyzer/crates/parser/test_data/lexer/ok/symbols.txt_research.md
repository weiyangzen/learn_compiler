# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/symbols.txt

## Purpose
Lexer fixture for successful tokenization of `symbols`. It records source input or expected token text used to validate `LexedStr::new` and literal/comment/frontmatter handling.

## Important APIs/Data Structures
No Rust API is exported; the important data is the fixture content itself and its basename topic `symbols`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/symbols.rs` source fixture.

## Control Flow
`tests.rs::lex_ok` or `tests.rs::lex_err` discovers the `.rs` fixture, calls `lex`, and compares rendered token/error lines with the expected file. Sample content:

```text
SEMICOLON ";"
WHITESPACE " "
COMMA ","
WHITESPACE " "
L_PAREN "("
WHITESPACE " "
R_PAREN ")"
WHITESPACE " "
L_CURLY "{"
WHITESPACE " "
R_CURLY "}"
WHITESPACE " "
L_BRACK "["
WHITESPACE " "
R_BRACK "]"
WHITESPACE " "
L_ANGLE "<"
WHITESPACE " "
R_ANGLE ">"
WHITESPACE " "
AT "@"
WHITESPACE " "
POUND "#"
WHITESPACE " "
TILDE "~"
WHITESPACE " "
QUESTION "?"
WHITESPACE " "
DOLLAR "$"
WHITESPACE " "
AMP "&"
WHITESPACE " "
PIPE "|"
WHITESPACE " "
PLUS "+"
WHITESPACE " "
STAR "*"
WHITESPACE " "
SLASH "/"...
```

## Dependencies
`LexedStr`, `rustc_lexer`, `rustc_literal_escaper`, `Edition` inference from optional `//@ edition:` comments, and `expect_file!` snapshots.

## Integration Points
Feeds the parser crate lexer regression suite. The resulting token stream is also the same representation later converted by `shortcuts::to_input` for parser tests.

## Risks
Small lexer diagnostic wording, token splitting, edition behavior, or literal escape validation changes will alter this fixture's expected output. For `.txt` files, staleness against the sibling `.rs` input is the main risk.

## Test/Build Signals
Run the parser crate lexer tests; this fixture is expected to lex without lexer errors and match `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/symbols.rs` source fixture.

# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/err/byte_char_literals.rs

## Purpose
Lexer fixture for error tokenization of `byte char literals`. It records source input or expected token text used to validate `LexedStr::new` and literal/comment/frontmatter handling.

## Important APIs/Data Structures
No Rust API is exported; the important data is the fixture content itself and its basename topic `byte char literals`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/err/byte_char_literals.rast` parser/lexer snapshot expectation.

## Control Flow
`tests.rs::lex_ok` or `tests.rs::lex_err` discovers the `.rs` fixture, calls `lex`, and compares rendered token/error lines with the expected file. Sample content:

```text
b''
b'\'
b'
'
b'spam'
b'\x0ff'
b'\"a'
b'\na'
b'\ra'
b'\ta'
b'\\a'
b'\'a'
b'\0a'
b'\u{0}x'
b'\u{1F63b}}'
b'\v'
b'\💩'
b'\●'
b'\\\r'
b'\x'
b'\x0'
b'\xf'
b'\xa'
b'\xx'
b'\xы'
b'\x🦀'
b'\xtt'
b'\u'
b'\u[0123]'
b'\u{0x}'
b'\u{'
b'\u{0000'
b'\u{}'
b'\u{_0000}'
b'\u{0000000}'
b'\u{FFFFFF}'
b'\u{ffffff}'
b'\u{ffffff}'
b'\u{DC00}'
b'\u{DDDD}'
b'\u{DFFF}'
b'\u{D800}'
b'\u{DAAA}'
b'\u{DBFF}'
```

## Dependencies
`LexedStr`, `rustc_lexer`, `rustc_literal_escaper`, `Edition` inference from optional `//@ edition:` comments, and `expect_file!` snapshots.

## Integration Points
Feeds the parser crate lexer regression suite. The resulting token stream is also the same representation later converted by `shortcuts::to_input` for parser tests.

## Risks
Small lexer diagnostic wording, token splitting, edition behavior, or literal escape validation changes will alter this fixture's expected output. For `.txt` files, staleness against the sibling `.rs` input is the main risk.

## Test/Build Signals
Run the parser crate lexer tests; this fixture is expected to produce lexer errors and match `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/err/byte_char_literals.rast` parser/lexer snapshot expectation.

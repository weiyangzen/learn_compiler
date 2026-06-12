# Research: sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/numbers.rs

## Purpose
Lexer fixture for successful tokenization of `numbers`. It records source input or expected token text used to validate `LexedStr::new` and literal/comment/frontmatter handling.

## Important APIs/Data Structures
No Rust API is exported; the important data is the fixture content itself and its basename topic `numbers`. Paired artifacts: `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/numbers.txt` lexer text expectation, `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/numbers.rast` parser/lexer snapshot expectation.

## Control Flow
`tests.rs::lex_ok` or `tests.rs::lex_err` discovers the `.rs` fixture, calls `lex`, and compares rendered token/error lines with the expected file. Sample content:

```text
0 00 0_ 0. 0z
01790 0b1790 0o1790 0x1790aAbBcCdDeEfF 001279 0_1279 0.1279 0e1279 0E1279
0..2
0.foo()
0e+1
0.e+1
0.0E-2
0___0.10000____0000e+111__
1i64 92.0f32 11__s
```

## Dependencies
`LexedStr`, `rustc_lexer`, `rustc_literal_escaper`, `Edition` inference from optional `//@ edition:` comments, and `expect_file!` snapshots.

## Integration Points
Feeds the parser crate lexer regression suite. The resulting token stream is also the same representation later converted by `shortcuts::to_input` for parser tests.

## Risks
Small lexer diagnostic wording, token splitting, edition behavior, or literal escape validation changes will alter this fixture's expected output. For `.txt` files, staleness against the sibling `.rs` input is the main risk.

## Test/Build Signals
Run the parser crate lexer tests; this fixture is expected to lex without lexer errors and match `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/numbers.txt` lexer text expectation, `sources/rust/src/tools/rust-analyzer/crates/parser/test_data/lexer/ok/numbers.rast` parser/lexer snapshot expectation.

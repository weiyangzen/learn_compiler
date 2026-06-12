# Research: sources/rust-clippy/clippy_dev/src/parse/cursor.rs

## Purpose
This file implements a small token cursor over Rust source for Clippy dev tooling. It supports pattern matching, captures, and searches over `rustc_lexer` tokens without building an AST.

## Important APIs/data structures
`Pat` enumerates matchable token patterns such as identifiers, delimiters, literals, comments, captures, and compound tokens. `Capture` stores byte positions and lengths. `Cursor` stores the source text, current byte position, current token, and lexer cursor.

## Control flow
`Cursor::new` primes the lexer. `step` advances. `match_impl` consumes whitespace and matches one pattern, optionally filling captures. Public methods such as `find_ident`, `find_any_ident`, `match_ident`, `capture_ident`, `find_pat`, `match_all`, and `match_pat` build higher-level parser behavior on top of `match_impl`.

## Dependencies
It depends on `rustc_lexer` token kinds and literal kinds. It is byte-offset based and assumes captures come from the same source text.

## Integration points
`parse.rs`, `new_lint.rs`, and `edit_lints.rs` use it to parse lint declarations, lint pass macros, module files, and token-safe renames.

## Risks
Some failed multi-token matches consume earlier tokens by design. Callers must account for cursor advancement and provide enough capture slots or the code panics.

## Test/build signals
There are no direct tests in this file; parser/generator commands are the practical validation path.

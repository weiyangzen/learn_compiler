# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/input.rs

## Purpose
Defines the parser's token-only input stream, deliberately separated from textual lexing and trivia.

## Important APIs/Data Structures
`Input::with_capacity`, `push`, `push_ident`, `was_joint`, `len`, and parser-only accessors `kind`, `contextual_kind`, `edition`, and `is_joint`. Data is stored as parallel vectors for token kind, contextual keyword kind, edition, and jointness bits.

## Control Flow
Callers push non-trivia tokens in order. Jointness is applied to the previous token with a packed `u64` bitset, allowing composite punctuation such as `::` or `>>=` to be recognized by the parser without storing textual tokens.

## Dependencies
Depends on `edition::Edition` and `SyntaxKind`; it is consumed directly by `Parser` and produced by `LexedStr::to_input` or macro token lowering.

## Integration Points
Sits between lexing/token-tree lowering and the grammar parser. Contextual keyword storage lets identifiers remain lexically `IDENT` while grammar code can remap them to contextual keyword syntax kinds.

## Risks
Incorrect jointness breaks composite-token parsing and float field-access splitting. `edition(idx)` assumes the index is in range, so parser code must not request edition past EOF except at valid positions.

## Test/Build Signals
Validated indirectly by prefix/top parser tests and lexer-to-parser conversion tests; failures usually appear as wrong composite operators, wrong contextual keyword handling, or parse snapshots consuming the wrong token count.

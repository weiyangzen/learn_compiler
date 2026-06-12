# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/token_set.rs

## Purpose
Defines a compact compile-time bitset for token `SyntaxKind` membership checks in grammar code.

## Important APIs/Data Structures
`TokenSet::EMPTY`, `TokenSet::new`, `union`, and `contains` over a `[u64; 3]` backing store.

## Control Flow
Each token kind discriminant indexes a bit position; debug assertions reject non-token syntax-node kinds based on `SHEBANG` as the last token-kind discriminant.

## Dependencies
Depends only on `SyntaxKind`.

## Integration Points
Used throughout grammar for FIRST and recovery sets, allowing const construction of token groups.

## Risks
Assumes all token kinds fit into three `u64` words and remain before `SHEBANG`. Generated syntax-kind ordering changes must preserve this invariant or update the bitset size/sentinel.

## Test/Build Signals
Includes `token_set_works_for_tokens`; broader grammar tests fail if FIRST/recovery membership is corrupted.

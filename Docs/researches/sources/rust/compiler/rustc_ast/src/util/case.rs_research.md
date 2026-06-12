# Research: sources/rust/compiler/rustc_ast/src/util/case.rs

## Purpose
This tiny utility defines whether a parser comparison should be case-sensitive or ASCII case-insensitive. It is used for recovery paths that want to recognize mistyped keywords such as `Fn` or `FN` without changing normal grammar matching.

## Important APIs/Data Structures
- `Case::Sensitive` requests exact matching.
- `Case::Insensitive` permits recovery-oriented case-insensitive matching.

## Control Flow
The enum carries policy only. Callers such as `Token::is_keyword_case` branch on the value and perform the actual keyword comparison.

## Dependencies
This file has no external dependencies beyond standard derive support.

## Integration Points
`token.rs` imports `Case` to support keyword recovery checks on identifier tokens. Parser diagnostics can thread this enum where they want to distinguish strict parsing from typo recovery.

## Risks
The enum should remain policy-only. Expanding it into Unicode case-folding or non-ASCII behavior would affect keyword recovery guarantees because Rust keywords are ASCII and current callers rely on ASCII-only matching.

## Test/Build Signals
There are no direct tests. Parser recovery tests that accept or reject differently cased keywords provide integration coverage.

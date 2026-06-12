# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports_granularity_default-with-dups.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Fixture metrics: 6 lines, 0 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `crate::lexer`, `crate::lexer::tokens::TokenData`, `crate::lexer::{tokens::TokenData}`, `crate::lexer::self`, `crate::lexer::{self}`, `crate::lexer::{self, tokens::TokenData}`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports_granularity_default-with-dups.rs`.

## Risks
main risk is treating the file as production code and removing odd spacing that rustfmt needs as fixture input.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.

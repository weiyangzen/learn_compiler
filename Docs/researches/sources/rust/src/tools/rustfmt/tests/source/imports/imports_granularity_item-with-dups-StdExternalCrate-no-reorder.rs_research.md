# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports_granularity_item-with-dups-StdExternalCrate-no-reorder.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `imports_granularity: Item`, `reorder_imports: false`, `group_imports: StdExternalCrate`. Fixture metrics: 13 lines, 3 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `crate::lexer`, `crate::lexer::tokens::TokenData`, `crate::lexer::{tokens::TokenData}`, `crate::lexer::self`, `crate::lexer::{self}`, `crate::lexer::{self, tokens::TokenData}`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports_granularity_item-with-dups-StdExternalCrate-no-reorder.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `imports_granularity: Item`, `reorder_imports: false`, `group_imports: StdExternalCrate`.

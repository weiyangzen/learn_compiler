# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/tests/prefix_entries.rs

## Purpose
Unit tests prefix parse entry points used by macro-by-example fragment parsing.

## Important APIs/Data Structures
Test functions cover `PrefixEntryPoint::{Vis, Block, Stmt, Pat, Ty, Expr, Path, Item, MetaItem}` through the local `check` helper.

## Control Flow
`check` lexes text, parses a prefix, sums consumed input-token counts from `Output::Step`, maps those counts back through the trivia-preserving `LexedStr`, and asserts the consumed text prefix.

## Dependencies
Depends on `Edition`, `LexedStr`, `PrefixEntryPoint`, and `Step`.

## Integration Points
Guards the parser contract used by macro fragments where parsing commits to a fragment kind and returns the longest/valid consumed prefix.

## Risks
Composite tokens and float splits affect consumed-token accounting. Changes to grammar recovery can alter prefix length even when final syntax trees still look reasonable.

## Test/Build Signals
Tests detect regressions in prefix consumption for visibility, statements, patterns, types, expressions, paths, items, and meta items.

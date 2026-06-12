# Research: sources/rust/src/tools/clippy/clippy_lints/src/excessive_nesting.rs

## Purpose
Defines `EXCESSIVE_NESTING`, a complexity lint that flags blocks and inline items nested deeper than the configured `excessive_nesting_threshold`.

## Important APIs/Data Structures
`ExcessiveNesting` stores the threshold and a `NodeSet` of nodes found too deep. `NestingVisitor` is an early AST visitor with a mutable nesting counter.

## Control Flow
`check_crate` runs a prepass when the threshold is nonzero. The visitor increments nesting for blocks, trait/impl items, and inline loaded modules, inserts over-threshold node ids, and stops descending once a node is marked. `check_block` and `check_item` later emit lints for stored node ids. Non-inline modules reset the nesting level.

## Dependencies
Uses early lint APIs, rustc AST visitor infrastructure, source snippets to confirm real brace blocks, macro span checks, and `clippy_config::Conf`.

## Integration Points
Runs as an `EarlyLintPass`, before HIR/typeck. The lint is inactive unless configured.

## Risks
Early linting cannot use richer proc-macro origin checks, so the code uses span/snippet guards. Snippet extraction determines whether a block looks like `{...}`.

## Test/Build Signals
Tests should configure thresholds, include nested blocks/items/modules, inline versus out-of-line modules, macro-generated blocks, and verify the lint only fires after the configured depth.

# Research: sources/rust/tests/ui/parser/suggest-static-for-global-var-mut.rs

## Purpose
This parser test verifies diagnostics for a mutable crate-level `let` binding. It complements immutable global-let tests by expecting guidance appropriate for mutable global storage.

## Important APIs/Data Structures
The file contains invalid top-level `let mut _data = vec![1,2,3];` and an empty `main`. The important syntax is the item-scope `let mut` declaration.

## Control Flow
At crate item scope, the parser encounters `let` and reports `expected item, found keyword 'let'`. Recovery skips the malformed item and parses `main`.

## Dependencies
The `vec!` macro appears in the malformed initializer, but the core check is parser behavior before normal item analysis. The test depends on top-level item parsing and mutable-global suggestion logic.

## Integration Points
The UI error annotation binds to the global `let`. This file integrates with diagnostic suggestions that should prefer `static`-style global declarations for mutable data rather than `const`.

## Risks
If parser recovery ignores `mut`, suggestions may become inappropriate. The initializer uses `vec!`, so later semantic validation of any suggested static form may require care if rustfix behavior is expanded.

## Test/Build Signals
The expected build fails with `expected item, found keyword 'let'`. The useful diagnostic signal is that mutable global intent is recognized separately from immutable global variables.

# Research: sources/rust/tests/ui/parser/suggest-const-for-global-var.rs

## Purpose
This parser test verifies diagnostics when a crate-level `let` binding is used where only items are allowed. It specifically supports suggestions that global immutable variables should be written as constants.

## Important APIs/Data Structures
The file contains invalid top-level `let X: i32 = 12;` and `main` that prints `X`. The important symbol is `X`, which is intentionally declared with statement syntax at item scope.

## Control Flow
The parser starts at crate item scope, sees `let`, and reports `expected item, found keyword 'let'`. Parsing then recovers enough to continue to `main`.

## Dependencies
The only external macro-like construct is standard `println!`, but the central test is parser-only at item scope. It depends on top-level item parsing diagnostics and suggestions for `const`.

## Integration Points
The inline UI annotation checks the primary parser error. The later reference to `X` helps ensure recovery retains enough structure for the file to be analyzed after the malformed item.

## Risks
Diagnostics could become too generic if parser item recovery changes. A suggestion that ignores immutability could conflict with the sibling mutable-global test that should prefer `static mut` or `static`.

## Test/Build Signals
The expected result is compile failure with `expected item, found keyword 'let'` at the global binding. A stable suggestion toward `const` is the practical diagnostic signal for this case.

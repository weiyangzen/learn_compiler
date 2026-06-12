# Research: sources/rust-clippy/clippy_lints/src/unnecessary_self_imports.rs

## Purpose
Defines `UNNECESSARY_SELF_IMPORTS`, warning on imports ending in `::{self}`.

## Important APIs/Data Structures
`UnnecessarySelfImports` is an early lint pass using `check_item`.

## Control Flow
The pass matches `use` items with a single nested `self` tree, finds the last prefix segment, and suggests replacing the suffix with the simpler import while preserving an alias if present.

## Dependencies
Uses rustc AST item/use-tree structures, keyword symbols, early lint context, and diagnostic suggestions.

## Integration Points
Runs as an `EarlyLintPass`, before type resolution, because the pattern is purely syntactic.

## Risks
The lint documents a semantic change: removing `::{self}` may also import non-module items at the same path and cause conflicts. Applicability is therefore maybe-incorrect.

## Test/Build Signals
Test `use std::io::{self};`, aliases, nested imports with additional items, globs, non-use items, and rustfmt-sensitive paths.

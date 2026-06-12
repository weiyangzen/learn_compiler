# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_iter_cloned.rs

## Purpose
Detects unnecessary `cloned` or `copied` iterator adapters, especially before `for` loops or consumers that can use references.

## Important APIs/Data Structures
Entry points are `pub fn check`, `pub fn check_for_loop_iter`, and `pub fn is_into_iter`. The module coordinates with `unnecessary_to_owned` for clone/copy-like calls.

## Control Flow
The main check analyzes a method call for `Iterator::cloned` or `Iterator::copied`, then inspects the consumer context to see whether references would suffice. The for-loop variant handles loop iterator expressions and can suggest removing the adapter or adjusting patterns.

## Dependencies
Uses iterator item types, trait resolution, parent-expression analysis, source snippets, and diagnostics.

## Integration Points
Emits the unnecessary cloned/copied lint through method-call analysis and is also called by `unnecessary_to_owned`.

## Risks
Removing `cloned` or `copied` can change item types and pattern binding modes. The lint must prove the consumer accepts references or produce conservative suggestions.

## Test/Build Signals
Tests should include adapters before loops, `into_iter`, consumers requiring owned values, copy versus clone items, and pattern adjustments.

# Research: sources/rust-clippy/clippy_lints/src/methods/readonly_write_lock.rs

## Purpose
Detects `RwLock::write` results used only for immutable access and suggests `read` instead.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper `is_unwrap_call` recognizes unwrap-like calls around lock acquisition so the lint can see through common `write().unwrap()` patterns.

## Control Flow
The check examines the parent usage of a write-lock call, peels unwraps where relevant, and determines whether the resulting guard is used immutably. If a write lock is unnecessary, it emits a suggestion changing `write` to `read`.

## Dependencies
Uses HIR parent inspection, method-call classification, type information, source snippets, and `span_lint_and_sugg`.

## Integration Points
Emits `READONLY_WRITE_LOCK` from the methods lint module. It relies on the method dispatcher to identify the original `write` call and receiver.

## Risks
Determining read-only use through chained calls can miss mutations hidden behind helper methods or macros. The lint should remain conservative.

## Test/Build Signals
Tests should include direct guards, `unwrap`, read-only method calls, actual mutable guard use, and macro-origin code.

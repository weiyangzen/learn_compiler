# Research: sources/rust-clippy/clippy_lints/src/methods/string_extend_chars.rs

## Purpose
Detects `String::extend(other.chars())` and suggests `push_str`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. It uses `method_chain_args` to recognize a `.chars()` argument and determines whether the target is `str` or `String`.

## Control Flow
The check first verifies the receiver is `String`. It then recognizes the `.chars()` chain on the argument, determines whether an `&` prefix is needed for the `push_str` argument, and emits the replacement.

## Dependencies
Uses type inspection, method-chain utilities, snippets with applicability, and diagnostics.

## Integration Points
Emits `STRING_EXTEND_CHARS` for candidate `extend` calls.

## Risks
The suggestion must preserve borrowing, especially for indexed string slices and owned `String` targets.

## Test/Build Signals
Tests should cover `&str`, `String`, indexed string slices, non-string `.chars()` sources, and applicability of inserted borrows.

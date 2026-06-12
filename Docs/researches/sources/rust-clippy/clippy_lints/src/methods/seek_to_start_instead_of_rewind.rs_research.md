# Research: sources/rust-clippy/clippy_lints/src/methods/seek_to_start_instead_of_rewind.rs

## Purpose
Flags `seek(SeekFrom::Start(0))` where `rewind()` is clearer.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, with inputs for the call, receiver, argument, and method-name span. It recognizes `SeekFrom::Start(0)` and checks usage of the `seek` result.

## Control Flow
The check confirms that the receiver implements `IoSeek`, the argument is the zero start variant, and the expression result can be ignored or unified appropriately. It then suggests replacing the method call with `rewind()`.

## Dependencies
Uses trait implementation checks, enum constructor matching, literal matching, `is_expr_used_or_unified`, diagnostics, and source spans.

## Integration Points
Emits `SEEK_TO_START_INSTEAD_OF_REWIND` from the parent methods lint.

## Risks
`seek` returns the new position while `rewind` returns unit-like success, so contexts using the return value must be avoided or handled carefully.

## Test/Build Signals
Tests should cover ignored return values, used return values, `Start(0)`, nonzero starts, non-`Seek` types, and suggestion spans.

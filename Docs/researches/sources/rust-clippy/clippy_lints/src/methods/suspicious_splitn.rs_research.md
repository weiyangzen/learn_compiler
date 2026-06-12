# Research: sources/rust-clippy/clippy_lints/src/methods/suspicious_splitn.rs

## Purpose
Warns about `splitn` or `rsplitn` calls with a count that produces surprising or useless behavior.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving method name, expression, receiver, and count.

## Control Flow
The check inspects the numeric count and emits a note when the limit makes the split suspicious, such as values too small to meaningfully split.

## Dependencies
Uses method symbols, diagnostics with notes, and HIR expression spans.

## Integration Points
Emits `SUSPICIOUS_SPLITN`, called by the method dispatcher after count extraction.

## Risks
Some low-count uses can be deliberate. Diagnostic wording should explain semantics rather than over-prescribe.

## Test/Build Signals
Tests should include count zero, count one, normal counts, `splitn` and `rsplitn`, and non-constant counts that are not handled here.

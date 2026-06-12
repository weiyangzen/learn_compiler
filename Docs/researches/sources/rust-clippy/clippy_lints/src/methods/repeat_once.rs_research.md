# Research: sources/rust-clippy/clippy_lints/src/methods/repeat_once.rs

## Purpose
Detects `.repeat(1)` on string-like values and suggests removing the redundant repeat.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, taking the call expression, receiver, and repeat count argument. It emits `REPEAT_ONCE`.

## Control Flow
The check verifies that the count argument is the integer literal `1`. Depending on the receiver type and expression shape, it suggests either the receiver itself, `to_string`, or a similar owned conversion that preserves the original result type.

## Dependencies
Uses HIR literal matching, type inspection, source snippets, and diagnostic suggestions.

## Integration Points
Called for candidate `repeat` method calls by the methods lint pass. It imports the lint constant from the parent module.

## Risks
The replacement must preserve whether the original result is an owned `String` or borrowed string expression. Literal and type edge cases can affect applicability.

## Test/Build Signals
Coverage should include string literals, `String` receivers, borrowed strings, counts other than one, and contexts where ownership matters.

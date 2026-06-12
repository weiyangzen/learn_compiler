# Research: sources/rust-clippy/clippy_lints/src/methods/suspicious_to_owned.rs

## Purpose
Detects suspicious `to_owned` calls where the receiver is already owned or the method likely does not do what the caller expects.

## Important APIs/Data Structures
The entry point is `pub fn check`, which returns a boolean indicating whether it emitted a lint. It receives the expression and method span.

## Control Flow
The function analyzes the resolved method and receiver type for known suspicious `to_owned` behavior. When matched, it emits `SUSPICIOUS_TO_OWNED` with explanatory labels or notes.

## Dependencies
Uses HIR/type resolution, method spans, and `span_lint_and_then`.

## Integration Points
Returns `true` to the caller when handled, allowing the parent methods lint to avoid duplicate checks for the same call.

## Risks
Ownership conversions are context-sensitive; false positives are possible if a type intentionally overloads clone/borrow-style APIs.

## Test/Build Signals
Tests should cover borrowed and owned receivers, trait-provided versus inherent methods, duplicate-lint prevention, and suggestion text.

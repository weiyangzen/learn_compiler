# Research: sources/rust-clippy/clippy_lints/src/methods/redundant_as_str.rs

## Purpose
Flags redundant `as_str` calls where the receiver is already usable as `str`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, which receives the full call, receiver, and call metadata. It uses receiver and result type information to decide whether the conversion is redundant.

## Control Flow
The check verifies that the call is an `as_str`-style conversion on an already string-compatible value. It then emits a direct replacement suggestion using the receiver snippet.

## Dependencies
Uses `span_lint_and_sugg`, HIR expressions, type-checking data, and snippet extraction.

## Integration Points
Emits `REDUNDANT_AS_STR` through the parent methods lint. The surrounding method-call matcher is responsible for selecting candidate `as_str` invocations.

## Risks
The main risk is removing an explicit method call where type inference or method resolution depended on the result type. Applicability should be tied to type certainty.

## Test/Build Signals
Tests should cover `String`, `&str`, chained calls, contexts requiring coercion, and non-string `as_str` methods.

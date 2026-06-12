# Research: sources/rust-clippy/clippy_lints/src/methods/return_and_then.rs

## Purpose
Suggests replacing a final `and_then` on `Option` or `Result` with the `?` operator and a local binding.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. It uses closure metadata, `potential_return_of_enclosing_body`, `for_each_unconsumed_temporary`, indentation helpers, and source snippets.

## Control Flow
The lint only proceeds when the expression can be a return value of the enclosing body and the receiver is `Option` or `Result`. It rejects cases with reference payloads and unconsumed temporaries. For closure arguments, it extracts the parameter and body, constructs `let param = recv?;` followed by the closure body, and blockifies the replacement when needed for `break` or match-arm contexts.

## Dependencies
Uses HIR parent nodes, type arguments, visitor utilities, snippet reindentation, and diagnostics.

## Integration Points
Emits `RETURN_AND_THEN`. It depends on method-call dispatch to pass the receiver and closure argument of `and_then`.

## Risks
Lifetime and temporary behavior are the main semantic risks, reflected in the guard against reference payloads with temporaries. Formatting is also context-sensitive.

## Test/Build Signals
Tests should include block tails, explicit returns, match arms, `break` expressions, reference payloads, temporaries, and multiline closure bodies.

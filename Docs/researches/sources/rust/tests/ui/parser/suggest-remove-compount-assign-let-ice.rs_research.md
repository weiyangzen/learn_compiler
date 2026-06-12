# Research: sources/rust/tests/ui/parser/suggest-remove-compount-assign-let-ice.rs

## Purpose
This regression test prevents an ICE when the parser or diagnostics recover from a compound assignment-looking operator in a `let` binding and the operator contains a multi-byte Unicode confusable. It is tied to rust-lang/rust issue 128845.

## Important APIs/Data Structures
The file contains `main` with `let x ➖= 1;`. The key token is Unicode `➖` followed by `=`, which visually resembles a minus compound assignment but is not an ASCII one-byte operator.

## Control Flow
Parsing reaches a `let` statement, then sees an invalid token sequence where a pattern/type/initializer form is expected. The compiler reports an unknown token and also recovers into an uninitialized reassignment diagnostic without slicing a span inside the Unicode codepoint.

## Dependencies
There are no external dependencies. The test depends on lexer tokenization, parser recovery for malformed `let` bindings, Unicode span handling, and diagnostic suggestion code.

## Integration Points
The UI annotations verify both the lexical `unknown start of token` error and the recovery error. The file integrates lexer byte-position correctness with parser suggestion generation.

## Risks
Any suggestion code that assumes operators are one byte can reintroduce codepoint boundary assertions. Diagnostic refactors that try to remove or rewrite the operator must use character-aware spans.

## Test/Build Signals
The expected build fails gracefully with the two annotated diagnostics and no internal compiler error. The absence of an ICE is the main success condition.

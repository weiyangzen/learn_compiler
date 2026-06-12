# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_closure_call.rs

## Purpose
Implements `REDUNDANT_CLOSURE_CALL`, detecting throwaway closures called where they are declared and closures assigned then immediately called once.

## Important APIs/Data Structures
`ReturnVisitor` rejects closure bodies containing `return` or `?`. `find_innermost_closure` follows nested closure bodies up to the call depth. `get_parent_call_exprs` finds chained calls such as `(|| || 1)()()`.

## Control Flow
`check_expr` handles direct closure calls, guards macro contexts, computes full call depth, finds the innermost safe closure, and suggests the body for zero-argument closures. `check_block` separately spots `let f = || ...; x = f();` when the closure is used once.

## Dependencies
Uses HIR visitors, parent-expression lookup, source suggestions, coroutine/async closure detection, macro expansion metadata, and nested body traversal.

## Integration Points
The lint is a late pass over expressions and blocks. It needs rustc HIR closure/coroutine desugaring to preserve async closure syntax in suggestions.

## Risks
Returns and `?` inside closures affect control flow and are excluded. Macro expansion contexts, async closure wrapper blocks, parenthesization, and closure usage counts are the main correctness risks.

## Test/Build Signals
Tests should cover nested immediate calls, async closures, closures with returns or `?`, macro-generated closures, single-use local closures, multi-use closures, and body block simplification.

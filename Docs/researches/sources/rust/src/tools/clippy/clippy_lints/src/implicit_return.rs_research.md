# Research: sources/rust/src/tools/clippy/clippy_lints/src/implicit_return.rs

## Purpose
This file implements `IMPLICIT_RETURN`, a restriction lint that suggests explicit `return` statements for final expressions and loop breaks that determine a function or closure result.

## Important APIs/Data Structures
`ImplicitReturn` is a `LateLintPass`. `LintLocation` tracks whether a diagnostic was emitted for a parent expression or inside a child. `lint_implicit_returns` recursively analyzes final expression forms. `lint_return`, `lint_break`, and `get_call_site` generate diagnostics and handle macro callsite spans.

## Control Flow
`check_fn` skips non-closure functions with default unit return, mismatched macro contexts, external macros, and unit/never result types. It unwraps async function and async closure bodies before analysis. The recursive analyzer descends through blocks, both arms of `if`, match arms, and loop breaks. It avoids already explicit `return`, unit/diverging final forms, and never-typed calls/operators. For normal value expressions it suggests `return expr`; for targeted loop breaks it suggests replacing `break value` with `return value`.

## Dependencies
The implementation uses async body helpers, await desugaring detection, source snippets, syntax context walking, HIR expression traversal without closures, typeck results, proc-macro detection, and lint diagnostics tied to HIR IDs.

## Integration Points
This standalone restriction lint runs on every function-like body, including closures. It integrates with async desugaring so diagnostics target the visible async body rather than compiler-generated wrappers.

## Risks
Macro context handling is complex: the code may choose to lint the parent callsite instead of inner generated expressions. Recursive control-flow analysis is syntactic and does not attempt full reachability beyond simple never-type checks.

## Test/Build Signals
Tests should include functions, closures, async functions, async closures, match arms, if/else branches, loops with valued breaks, awaits, macro-generated final expressions, unit returns, never expressions, and explicit `return` suppression.

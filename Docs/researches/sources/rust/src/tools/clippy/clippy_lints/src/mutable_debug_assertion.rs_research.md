# Research: sources/rust/src/tools/clippy/clippy_lints/src/mutable_debug_assertion.rs

## Purpose
Implements `DEBUG_ASSERT_WITH_MUT_CALL`, warning when `debug_assert!`, `debug_assert_eq!`, or `debug_assert_ne!` evaluates expressions that may mutate state.

## Important APIs/Data Structures
`DebugAssertWithMutCall` is the pass. `check_arg` uses `MutArgVisitor`, which tracks the outer expression span and whether a mutable operation has been found.

## Control Flow
`check_expr` identifies debug-assert macros by diagnostic name and extracts their checked arguments. `MutArgVisitor` scans each argument and flags explicit `&mut`, conditional expressions, and path adjustments to mutable references. It skips await desugar matches. On detection, the lint reports the relevant expression span.

## Dependencies
Uses Clippy macro helpers, HIR visitor APIs, type adjustment tables, diagnostic symbols, nested body filtering, and diagnostics.

## Integration Points
Registered with `declare_lint_pass!(DebugAssertWithMutCall => [DEBUG_ASSERT_WITH_MUT_CALL])` as a late expression lint.

## Risks
The mutability heuristic is intentionally broad because debug assertions disappear in release builds. It may miss mutation hidden behind shared references or function internals, and may flag conditionals conservatively.

## Test/Build Signals
Tests should cover all debug assert macros, `&mut` arguments, auto-borrow adjustments, conditionals, await expressions, normal assert macros, method calls with mutable receivers, and release/debug semantic examples.

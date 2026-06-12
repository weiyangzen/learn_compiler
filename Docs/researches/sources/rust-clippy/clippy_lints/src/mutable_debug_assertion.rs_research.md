# Research: sources/rust-clippy/clippy_lints/src/mutable_debug_assertion.rs

## Purpose
Implements `DEBUG_ASSERT_WITH_MUT_CALL`, warning when `debug_assert!`, `debug_assert_eq!`, or `debug_assert_ne!` arguments call code with mutable arguments, since debug assertions are removed in release builds.

## Important APIs/Data Structures
`DebugAssertWithMutCall` is the pass. `MutArgVisitor` tracks an optional outer expression span and whether a mutable argument was found. It looks for explicit `&mut` borrows and coercion adjustments to mutable references.

## Control Flow
`check_expr` identifies debug assertion macro calls using `root_macro_call_first_node` and assertion argument extractors. Each relevant assertion argument is visited by `check_arg`. The visitor records the top expression span, stops when it finds an explicit mutable borrow or mutable-reference adjustment, ignores await desugar matches, and reports the first enclosing expression span.

## Dependencies
The lint depends on Clippy macro parsing utilities, rustc diagnostic macro symbols, HIR visitors, type adjustments, and nested-body traversal.

## Integration Points
It is registered with `declare_lint_pass!(DebugAssertWithMutCall => [DEBUG_ASSERT_WITH_MUT_CALL])`. It specifically targets debug assertion macros, not normal `assert!`.

## Risks
The lint detects mutable arguments, not all possible side effects. It may miss mutation hidden behind interior mutability or called functions without mutable-reference arguments. It intentionally avoids await desugar internals.

## Test/Build Signals
Tests should cover all debug assert forms, explicit `&mut`, auto-borrow adjustments, immutable arguments, normal asserts, await contexts, nested calls, and method calls mutating through `&mut self`.

# Research: sources/rust-clippy/clippy_lints/src/missing_assert_message.rs

## Purpose
Implements `MISSING_ASSERT_MESSAGE`, a restriction lint that reports `assert!`, `debug_assert!`, `assert_eq!`, `assert_ne!`, and debug variants when they use the default panic message outside test contexts.

## Important APIs/Data Structures
`MissingAssertMessage` is the late lint pass. It uses `root_macro_call_first_node`, `find_assert_args`, and `find_assert_eq_args` to identify assertion macro expansions and obtain the generated panic expansion.

## Control Flow
`check_expr` first resolves the root macro call and classifies single-argument assertions versus equality assertions. It skips expressions inside tests. It extracts the panic expansion for the macro form and calls `is_default_message`; if true, it emits a lint on the macro call span with a help message to describe why assertion failure is problematic.

## Dependencies
The lint depends on Clippy macro-analysis utilities, `is_in_test`, rustc diagnostic names for assertion macros, and late HIR expression traversal.

## Integration Points
The pass is registered by `declare_lint_pass!(MissingAssertMessage => [MISSING_ASSERT_MESSAGE])`. It integrates tightly with macro expansion metadata rather than matching source text.

## Risks
It cannot judge message quality, only presence. Macro expansion changes in rustc or assertion macro internals could affect `find_assert_args` and default-message detection. It intentionally skips tests to avoid noise.

## Test/Build Signals
Tests should cover every assert/debug assert macro form, custom messages, default messages, test modules/functions, nested macros, and non-assert macros. Build signals include macro utility and diagnostic symbol changes.

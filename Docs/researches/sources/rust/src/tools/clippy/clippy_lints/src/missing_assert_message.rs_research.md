# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_assert_message.rs

## Purpose
Implements `MISSING_ASSERT_MESSAGE`, warning on assert macros without custom panic messages outside test code.

## Important APIs/Data Structures
`MissingAssertMessage` is a late pass. It uses `root_macro_call_first_node`, diagnostic macro names, `find_assert_args`, `find_assert_eq_args`, and the returned panic expansion's `is_default_message`.

## Control Flow
`check_expr` identifies root assert/debug_assert/assert_eq/assert_ne macro calls. It skips non-assert macros and expressions inside tests. It extracts the macro's panic expansion according to macro arity and emits a lint if the expansion represents the default message.

## Dependencies
Depends on Clippy macro helpers, test-context detection, rustc diagnostic names under `sym`, HIR expressions, and diagnostic help output.

## Integration Points
Registered via `declare_lint_pass!(MissingAssertMessage => [MISSING_ASSERT_MESSAGE])` and runs on late HIR expressions.

## Risks
Macro matching depends on rustc diagnostic names and Clippy's macro argument extraction. It cannot judge message quality and intentionally skips tests to reduce noise.

## Test/Build Signals
Tests should cover all assert/debug_assert variants, custom formatted messages, default messages, non-test versus test contexts, nested macro calls, and macro aliases or wrappers that should not be recognized.

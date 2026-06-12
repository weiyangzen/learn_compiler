# Research: sources/rust/compiler/rustc_builtin_macros/src/assert/context.rs

## Purpose
Builds the richer `generic_assert` expansion used by `assert!` when no custom message is supplied. It rewrites the assertion condition to capture printable variable values and constructs a panic message including those captures.

## Important APIs/Data Structures
- `Context<'cx, 'a>` owns generated statements, format text, seen paths, and capture state.
- `Context::build` produces the final block expression for the expanded assertion.
- `manage_cond_expr`, `manage_initial_capture`, and `manage_try_capture` recursively rewrite candidate expressions and insert capture logic.
- `Capture` records each generated `__captureN` declaration and identifier.
- Helper constructors `expr_addr_of_mut`, `expr_method_call`, `expr_paren`, and `escape_to_fmt` build reusable AST fragments.

## Control Flow
`build` pretty-prints the original condition, walks and rewrites it with `manage_cond_expr`, creates imports for `TryCaptureGeneric` and `TryCapturePrintable`, builds a panic macro invocation, and wraps the negated condition in `intrinsics::unlikely`. The expression walker captures simple one-segment paths, tracks duplicate identifiers, and changes behavior depending on whether a surrounding operator consumes the value. Captures that can be delayed are put in `best_case_captures`; others are embedded directly in expression blocks to preserve evaluation semantics.

## Dependencies
Uses rustc AST/token builders, `rustc_ast_pretty`, `FxHashSet`, `thin_vec`, and `ExtCtxt`. It relies on standard-library/internal paths under `asserting::{Capture, Wrapper, TryCaptureGeneric, TryCapturePrintable}` and `intrinsics::unlikely`.

## Integration Points
Called only from `assert.rs` when `cx.ecfg.features.generic_assert()` is enabled. Its generated code depends on library-side `core::asserting` support and on panic macro path selection supplied by the caller.

## Risks
The visitor lists many `ExprKind` variants explicitly; new AST variants must be classified or tests should catch drift. Capture insertion can alter borrow, move, or side-effect timing if `is_consumed` handling is wrong. Formatting uses escaped pretty-printed source and generated capture variables, so both hygiene and format-string escaping are important.

## Test/Build Signals
Look for UI tests around RFC 2011 nicer assert messages, all expression kinds, duplicate capture suppression, side-effect preservation, and generic assert feature gating. Compiler build failures may appear when `ExprKind` changes or when `core::asserting` API names change.

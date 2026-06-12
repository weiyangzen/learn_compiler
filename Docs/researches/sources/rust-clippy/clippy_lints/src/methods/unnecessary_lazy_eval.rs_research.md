# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_lazy_eval.rs

## Purpose
Detects lazy fallback closures that do not need to be lazy, such as simple `unwrap_or_else` closures on `Option` or `Result`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, returning `bool` to indicate whether it emitted. It receives the call, receiver, closure argument, and the eager method name to suggest.

## Control Flow
The check confirms the receiver is `Option`, `Result`, or `bool`, and the argument is a closure. It rejects closures using their parameters or proc-macro spans. If the closure body can be eagerly evaluated, it suggests replacing the method name and passing the body expression directly, with applicability based on closure signature simplicity.

## Dependencies
Uses eager/lazy analysis, binding usage analysis, proc-macro filtering, HIR closure details, snippets, and diagnostics.

## Integration Points
Emits `UNNECESSARY_LAZY_EVALUATIONS` and returns a handled flag to the parent method lint.

## Risks
Eager evaluation changes when side effects occur, so the helper only accepts expressions classified as safe for eager evaluation.

## Test/Build Signals
Tests should cover unused closure parameters, used parameters, side-effecting bodies, bool `then`, proc macros, explicit return types, and applicability downgrades.

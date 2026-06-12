# Research: sources/rust/src/tools/clippy/clippy_lints/src/option_if_let_else.rs

## Purpose

Detects `if let Some/Ok ... else ...` and two-arm `match` expressions that can be written as `map_or` or `map_or_else`.

## Important APIs/Data Structures

`OptionOccurrence` stores the receiver, method name, some-arm closure, and none/err expression. Major helpers include `try_get_option_occurrence`, `detect_option_if_let_else`, `detect_option_match`, `try_convert_match`, `ConditionVisitor`, and `ReferenceVisitor`.

## Control Flow

The pass skips macros and const contexts, detects if-let or normal match shapes, validates the `Some`/`Ok` binding, checks closure-move safety, borrow conflicts, arm coercions, and eager-vs-lazy else evaluation, then emits a `receiver.map_or(_ , |x| _)` or `map_or_else` suggestion.

## Dependencies

Depends on many Clippy helpers for higher-level HIR matching, capture analysis, eager/lazy choice, const-context detection, Option/Result pattern recognition, snippets, and rustc visitor infrastructure.

## Integration Points

Runs as a standalone `LateLintPass`, not through `operators`. It integrates with Option and Result lang items and closure-capture analysis to avoid invalid rewrites.

## Risks

The suggestion is maybe-incorrect because closure capture, borrow, coercion, and control-flow interactions are subtle. The file contains conservative guards for break/continue-like closure incompatibilities and shared mutable borrow conflicts.

## Test/Build Signals

Signals include UI tests for if-let and match forms, Option and Result, eager vs lazy else arms, borrow conflicts, const contexts, macro suppression, arm coercions, and closure capture safety.

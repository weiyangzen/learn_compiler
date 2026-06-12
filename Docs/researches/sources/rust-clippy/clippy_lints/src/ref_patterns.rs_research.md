# Research: sources/rust-clippy/clippy_lints/src/ref_patterns.rs

## Purpose
This file implements `REF_PATTERNS`, a restriction lint that reports the use of the `ref` binding mode in patterns and suggests preferring explicit reference patterns.

## Important APIs/Data Structures
The lint pass is `RefPatterns`. It inspects AST `PatKind::Ident(BindingMode::REF, _, _)` before HIR lowering.

## Control Flow
`check_pat` runs on each AST pattern. If the pattern is a `ref` identifier binding and the span is not from expansion, it emits `REF_PATTERNS` with a help message suggesting `&` for clarity.

## Dependencies
It uses early lint context, AST pattern/binding-mode structures, `span_lint_and_then`, and `declare_lint_pass`.

## Integration Points
This is an early restriction lint, independent of type checking. It catches source-level `ref` syntax directly.

## Risks
The lint is stylistic and may be noisy in codebases that intentionally use `ref` for pattern ergonomics. It emits help rather than an automatic rewrite because a correct rewrite often requires changing the matched expression.

## Test/Build Signals
Tests should include `let`, `if let`, match arms, nested patterns, macro-generated patterns, and non-`ref` bindings. Build risks are AST binding-mode API changes.

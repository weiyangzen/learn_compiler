# Research: sources/rust/src/tools/clippy/clippy_lints/src/let_with_type_underscore.rs

## Purpose
This file implements `UNDERSCORE_TYPED`, an early lint for explicit type annotations of `_` in local variable declarations. It flags code such as `let x: _ = expr;`, where the annotation adds noise without naming a concrete type.

## Important APIs/Data Structures
The pass is `UnderscoreTyped`, declared through `declare_lint_pass!` and implemented as an `EarlyLintPass`. It inspects AST `Local` nodes and their optional type. It uses `rustc_ast::TyKind` to detect inferred underscore types and source span helpers for suggestions.

## Control Flow
During `check_local`, the pass checks whether the local declaration has a type annotation whose kind is `_`. It skips macro/proc-macro generated spans. For direct matches, it emits a lint and suggests removing the `: _` annotation by targeting the span between the pattern and initializer/type punctuation.

## Dependencies
The file depends on rustc AST local/type nodes, early lint context, proc-macro detection, source span utilities, and Clippy diagnostics.

## Integration Points
`lib.rs` registers `UnderscoreTyped` in the early lint pass array. Its early-pass placement is appropriate because the syntax-level `_` annotation is easiest to detect before HIR/type lowering.

## Risks
Suggestion span construction is the main risk, especially for unusual formatting, attributes, or macro-generated locals. The macro/proc-macro filters reduce bad edits. The lint intentionally does not inspect semantic type inference.

## Test/Build Signals
Tests should cover `let x: _ = ...`, pattern bindings, macro expansions, proc-macro code, formatted whitespace, and declarations with concrete types that should not lint. Build signals are early-pass compilation and correct AST type matching.

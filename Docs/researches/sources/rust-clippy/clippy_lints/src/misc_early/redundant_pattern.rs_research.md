# Research: sources/rust-clippy/clippy_lints/src/misc_early/redundant_pattern.rs

## Purpose
Implements `REDUNDANT_PATTERN`, warning on `name @ _` patterns that can be written as direct bindings.

## Important APIs/Data Structures
The helper API is `check(cx, pat)`. It matches `PatKind::Ident(binding_mode, ident, Some(right))` where `right` is `PatKind::Wild`.

## Control Flow
When the exact `ident @ _` shape is found, the helper emits a machine-applicable replacement containing the binding annotation prefix and identifier name, such as `ref x` or `mut x` as appropriate.

## Dependencies
It depends on rustc AST pattern kinds, `EarlyContext`, `Applicability`, and `span_lint_and_sugg`.

## Integration Points
`misc_early/mod.rs` invokes it from the combined early pass's `check_pat`, alongside other pattern simplification lints.

## Risks
The lint is purely syntactic and relies on `BindingMode::prefix_str` preserving the intended binding mode. It does not perform semantic checks because `name @ _` is always redundant in the targeted form.

## Test/Build Signals
Tests should include plain, `mut`, and `ref` bindings, non-wild subpatterns that should not lint, and pattern contexts such as `match`, `if let`, and `let`.

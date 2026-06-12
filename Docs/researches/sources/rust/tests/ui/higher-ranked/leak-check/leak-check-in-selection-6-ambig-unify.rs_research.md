# Research: sources/rust/tests/ui/higher-ranked/leak-check/leak-check-in-selection-6-ambig-unify.rs

## Purpose
The new trait solver does not return region constraints if the goal is still ambiguous. This should cause the following test to fail with ambiguity as even if `(): LeakCheckFailure<'static, '!b, V>` unifies `'!b` with `'static`, we erase all region constraints. However, we do still unify the var_value for `'b` with `'static`, causing us to return this requirement via the `var_values` even if. It belongs to the `higher-ranked trait bound leak checking` cluster and exercises placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Ambig`, `Id`, `LeakCheckFailure`, `Trait`; functions `impls_trait`, `main`.
- Language constructs counted in the file include `1` higher-ranked binder occurrence(s), `4` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `0` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: old next`, `//@ ignore-compare-mode-next-solver (explicit revisions)`, `//@[next] compile-flags: -Znext-solver`.
- Expected diagnostics include: `ERROR type annotations needed`.
- Local metrics: `34` line(s), `2` function(s), `4` trait(s), `0` impl block(s), and `0` macro definition(s).

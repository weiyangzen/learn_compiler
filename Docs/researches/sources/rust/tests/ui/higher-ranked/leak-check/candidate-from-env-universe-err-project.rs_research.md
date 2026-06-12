# Research: sources/rust/tests/ui/higher-ranked/leak-check/candidate-from-env-universe-err-project.rs

## Purpose
cc #119820 the behavior is inconsistent as we discard the where-bound candidate for trait goals due to the leak check, but did not do so for projection candidates and during normalization. This results in an inconsistency between `Trait` and `Projection` goals as normalizing always constraints the normalized-to term. It belongs to the `higher-ranked trait bound leak checking` cluster and exercises placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations. The compiletest mode is `compiletest UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Trait`; type aliases `Assoc`; functions `trait_bound`, `projection_bound`, `function1`, `function2`, `function3`, `main`.
- Language constructs counted in the file include `6` higher-ranked binder occurrence(s), `1` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `0` `match` expression(s), `0` assertion macro call(s), and `1` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations.

## Risks
- Compiler changes around placeholder region universes, trait selection, and rejection of lifetime leaks through HRTB obligations can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- Compiletest directives present: `//@ revisions: next current`, `//@ ignore-compare-mode-next-solver (explicit revisions)`, `//@[next] compile-flags: -Znext-solver`.
- The file has no `//~` expected-error annotations; the signal is successful checking/building/running unless the harness mode says otherwise.
- Local metrics: `59` line(s), `6` function(s), `1` trait(s), `0` impl block(s), and `0` macro definition(s).

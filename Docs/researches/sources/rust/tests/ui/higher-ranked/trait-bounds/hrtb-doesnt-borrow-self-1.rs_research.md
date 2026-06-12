# Research: sources/rust/tests/ui/higher-ranked/trait-bounds/hrtb-doesnt-borrow-self-1.rs

## Purpose
rust-lang/rust#30786: the use of `for<'b> &'b mut A: Stream<Item=T>` should act as assertion that item does not borrow from its stream; but an earlier buggy rustc allowed `.map(|x: &_| x)` which does have such an item. This tests double-checks that we do not allow such behavior to leak through again. It belongs to the `higher-ranked trait bounds` cluster and exercises HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior. The compiletest mode is `diagnostic UI test`, so success is determined by the harness behavior rather than by a standalone library API.

## Important APIs and Data Structures
- The important local surface consists of traits `Stream`, `StreamExt`; structs `Repeat`, `Map`, `Filter`; type aliases `Item`; functions `next`, `mapx`, `filterx`, `countx`, `variant1`, `main`.
- Language constructs counted in the file include `7` higher-ranked binder occurrence(s), `0` `impl Trait`-style occurrence(s), `0` range-pattern token occurrence(s), `1` `match` expression(s), `0` assertion macro call(s), and `4` closure literal(s).

## Control Flow
- Execution or type checking enters through `main`, which constructs the test scenario and invokes the local helpers, macros, or trait obligations.
- The negative path is explicit: `1` expected diagnostic annotation(s) mark the spans that must be rejected.
- Higher-ranked obligations are introduced through `for<...>` binders and then flow into trait selection, coercion, projection, or lifetime comparison.

## Dependencies
- self-contained Rust source using the standard prelude and compiletest harness only

## Integration Points
- Integrated through Rust's `tests/ui` compiletest harness; the file path and directives determine whether the harness runs, builds, checks, or compares diagnostics.
- The test feeds the compiler components associated with HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior.
- The `//~` annotations are the contract with stderr normalization: changing wording, spans, or emission order can invalidate the test.

## Risks
- Compiler changes around HRTB parsing, trait solving, object bounds, associated types, and diagnostic behavior can flip this test between pass and fail even when the Rust source appears small.
- Because this is a UI test, diagnostic wording, labels, and span placement are part of the observable behavior when expected-error annotations are present.
- HRTB fixtures are especially sensitive to placeholder universes, leak checking, variance, and normalization under binders.

## Test and Build Signals
- No explicit `//@` directive is present, so default UI-test behavior and any `//~` annotations carry the build signal.
- Expected diagnostics include: `ERROR the method \`filterx\` exists for struct`.
- Local metrics: `118` line(s), `6` function(s), `2` trait(s), `0` impl block(s), and `0` macro definition(s).

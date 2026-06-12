# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-58662-coroutine-with-lifetime.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints, closure typing, coroutine lowering. It is tied to regression issue(s) #58662.

## Important APIs/Data Structures
- Important declarations include `type RandCoroutine` at line 9; `fn rand_coroutine` at line 11; `type RandCoroutineWithIndirection` at line 21; `fn rand_coroutine_with_indirection` at line 23; `fn helper` at line 24; `fn main` at line 37.
- Enabled unstable features include `coroutines`, `coroutine_trait`, `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. `match` expressions are part of the control flow and exercise arm unification or pattern typing. Looping constructs are present and may affect break-value typing, iterator lookup, or divergence handling. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
imports `std::ops::{Coroutine, CoroutineState}`, `std::pin::Pin`; feature gates `coroutines`, `coroutine_trait`, `type_alias_impl_trait`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

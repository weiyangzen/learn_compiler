# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-66580-closure-coherence.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, closure typing, coherence. It is tied to regression issue(s) #66580. Top-level comments frame the case as: `Regression test for issue #66580`; `Ensures that we don't try to determine whether a closure`; `is foreign when it's the underlying type of an opaque type`.

## Important APIs/Data Structures
- Important declarations include `type Closure` at line 7; `fn closure` at line 10; `struct Wrap` at line 14; `impl Wrap` at line 18; `impl` at line 20; `fn main` at line 22.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`.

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

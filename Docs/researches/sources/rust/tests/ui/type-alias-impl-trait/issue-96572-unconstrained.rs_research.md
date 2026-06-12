# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-96572-unconstrained.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, unconstrained generics. It is tied to regression issue(s) #96572.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 6; `type T` at line 7; `fn upvar` at line 15; `struct Foo` at line 17; `type T` at line 19; `fn r#struct` at line 26; `struct Foo` at line 28; `type U` at line 30; `type T` at line 36; `fn foo` at line 39; `type U` at line 45; `fn bar` at line 48; `type V` at line 58; `fn baz` at line 61; 2 additional item declarations.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. `match` expressions are part of the control flow and exercise arm unification or pattern typing. Conditional expressions contribute branch coercion or expected-type propagation. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`, `@ revisions: default edition2021`, `@[edition2021]edition: 2021`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`; `@ revisions: default edition2021`; `@[edition2021]edition: 2021`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

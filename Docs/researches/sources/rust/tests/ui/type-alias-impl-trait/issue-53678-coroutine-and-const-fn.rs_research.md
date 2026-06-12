# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-53678-coroutine-and-const-fn.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, coroutine lowering, const generics or const contexts. It is tied to regression issue(s) #53678.

## Important APIs/Data Structures
- Important declarations include `type CoroOnce` at line 8; `const fn` at line 11; `const FOO` at line 20; `fn main` at line 22.
- Enabled unstable features include `coroutines`, `coroutine_trait`, `rustc_attrs`, `const_async_blocks`, `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
imports `std::ops::Coroutine`; feature gates `coroutines`, `coroutine_trait`, `rustc_attrs`, `const_async_blocks`, `type_alias_impl_trait`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

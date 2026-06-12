# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-58662-simplified.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are `impl Trait` lowering. It is tied to regression issue(s) #58662.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 6; `impl` at line 8; `type Foo` at line 10; `fn foo` at line 13; `fn helper` at line 14; `fn main` at line 21.
- Enabled unstable features include `coroutines`, `coroutine_trait`, `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `coroutines`, `coroutine_trait`, `type_alias_impl_trait`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

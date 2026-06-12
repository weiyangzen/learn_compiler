# Research: sources/rust/tests/ui/type-alias-impl-trait/method_resolution5.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. Top-level comments frame the case as: `! Even though Bar<u32>::foo is defining Foo, the old solver does`; `! not figure out that u32 is the hidden type of Foo to call bar.`.

## Important APIs/Data Structures
- Important declarations include `type Foo` at line 10; `struct Bar` at line 12; `impl Bar` at line 14; `fn bar` at line 16; `impl Bar` at line 21; `fn foo` at line 23; `fn foo` at line 29; `fn main` at line 33.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@[next] compile-flags: -Znext-solver`, `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@[next] compile-flags: -Znext-solver`; `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

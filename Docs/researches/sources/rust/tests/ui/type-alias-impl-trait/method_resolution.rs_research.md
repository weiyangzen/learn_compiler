# Research: sources/rust/tests/ui/type-alias-impl-trait/method_resolution.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. Top-level comments frame the case as: `! Bar<u32>::foo is not defining Foo, so it cannot rely on the fact that`; `! u32 is the hidden type of Foo to call bar`.

## Important APIs/Data Structures
- Important declarations include `type Foo` at line 9; `struct Bar` at line 11; `impl Bar` at line 13; `fn bar` at line 15; `impl Bar` at line 20; `fn foo` at line 21; `fn foo` at line 28; `fn main` at line 32.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ revisions: current next`, `@[next] compile-flags: -Znext-solver`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ revisions: current next`; `@[next] compile-flags: -Znext-solver`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 23 (` no method named `bar``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.

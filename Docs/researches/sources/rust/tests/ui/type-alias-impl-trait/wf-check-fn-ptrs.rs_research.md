# Research: sources/rust/tests/ui/type-alias-impl-trait/wf-check-fn-ptrs.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are well-formedness. Top-level comments frame the case as: `function pointers don't have any obligations on them,`; `thus the above compiles. It's obviously unsound to just`; `procure a FooFn from the ether without making sure that`.

## Important APIs/Data Structures
- Important declarations include `trait Bar` at line 5; `fn bar` at line 6; `type FooFn` at line 9; `fn foo` at line 12; `fn mop` at line 13; `fn main` at line 23.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ build-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ build-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.

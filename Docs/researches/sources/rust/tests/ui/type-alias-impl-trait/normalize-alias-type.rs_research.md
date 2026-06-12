# Research: sources/rust/tests/ui/type-alias-impl-trait/normalize-alias-type.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior.

## Important APIs/Data Structures
- Important declarations include `trait Tr` at line 5; `fn get` at line 6; `impl Tr` at line 9; `fn get` at line 11; `fn tr1` at line 16; `struct Inner` at line 20; `impl Tr` at line 23; `fn get` at line 24; `type X` at line 29; `fn tr2` at line 32.
- Enabled unstable features include `type_alias_impl_trait`, which are part of the tested compiler surface.
- Opaque aliases are central: the hidden type is inferred from defining uses and then related to trait bounds, impl headers, or call sites.

## Control Flow
The file is organized around helper functions whose signatures or bodies instantiate the type-system case under test.

## Dependencies
feature gates `type_alias_impl_trait`; UI-test directives `@ check-pass`, `@ compile-flags: -Z mir-opt-level=3`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.

## Test/Build Signals
- Directives: `@ check-pass`; `@ compile-flags: -Z mir-opt-level=3`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

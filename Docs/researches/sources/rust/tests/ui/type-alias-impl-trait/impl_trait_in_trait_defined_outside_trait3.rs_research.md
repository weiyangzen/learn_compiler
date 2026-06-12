# Research: sources/rust/tests/ui/type-alias-impl-trait/impl_trait_in_trait_defined_outside_trait3.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are opaque type reveal/normalization, `impl Trait` lowering, associated types, const generics or const contexts. Top-level comments frame the case as: `! Check that non-defining assoc items can use the opaque type`; `! opaquely.`.

## Important APIs/Data Structures
- Important declarations include `trait Trait` at line 8; `type Assoc` at line 9; `fn foo` at line 10; `fn bar` at line 11; `impl Trait` at line 14; `type Assoc` at line 15; `fn foo` at line 16; `fn bar` at line 19; `trait Trait2` at line 24; `type Assoc` at line 25; `const FOO` at line 26; `const BAR` at line 27; `impl Trait2` at line 30; `type Assoc` at line 31; 3 additional item declarations.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
feature gates `impl_trait_in_assoc_type`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

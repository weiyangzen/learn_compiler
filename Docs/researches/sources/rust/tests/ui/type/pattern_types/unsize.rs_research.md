# Research: sources/rust/tests/ui/type/pattern_types/unsize.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are `impl Trait` lowering, trait objects, const generics or const contexts, pattern type constraints. Top-level comments frame the case as: `! Show that pattern-types with pointer base types can be part of unsizing coercions`.

## Important APIs/Data Structures
- Important declarations include `type NonNull` at line 9; `trait Trait` at line 11; `impl Trait` at line 12; `impl Trait` at line 13; `fn main` at line 15.
- Enabled unstable features include `pattern_type_macro`, `pattern_types`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_type_macro`, `pattern_types`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- TAIT and opaque-type tests are sensitive to reveal mode, defining-use checks, hidden-type normalization, and generic/lifetime capture changes.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

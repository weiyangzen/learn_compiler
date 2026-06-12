# Research: sources/rust/tests/ui/type/pattern_types/chars.rs

## Purpose
This Rust UI test covers experimental pattern type checking. The local stress points are const generics or const contexts, pattern type constraints. Top-level comments frame the case as: `! Check that chars can be used in ranges`.

## Important APIs/Data Structures
- Important declarations include `const LOWERCASE` at line 10; `fn main` at line 12.
- Enabled unstable features include `pattern_types`, `pattern_type_macro`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::pat::pattern_type`; feature gates `pattern_types`, `pattern_type_macro`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

# Research: sources/rust/tests/ui/associated-types/recursive-enum-with-assoc-type-selfref.rs

## Purpose
This Rust UI test exercises associated type well-formedness cycles and recursion handling in `sources/rust/tests/ui/associated-types/recursive-enum-with-assoc-type-selfref.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Parameters`
- Structs: `RP`, `BP`, `Y`
- Enums: `X`
- Functions: `main`
- Impl blocks: `impl <'a> Parameters for RP<'a>`; `impl Parameters for BP`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![allow(unused_variables)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for associated type well-formedness cycles and recursion handling.
- Harness directives shape compilation: `//@ run-pass`
- Relevant language/compiler subsystems: associated type bindings, impl Trait, borrow checker interactions.

## Risks
- Trait solver or normalization changes can alter obligation ordering, overflow behavior, or the exact diagnostic site.
- Associated type projection tests are sensitive to false cycles, unconstrained parameters, and differences between definition-time and use-site obligations.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ run-pass`
- Feature/attribute gates in source: `#![allow(unused_variables)]`
- The file is expected to compile and run under the UI harness.

## Source Cues
- line 3: `pub trait Parameters { type SelfRef; }`
- line 9: `impl Parameters for BP { type SelfRef = Box<X<BP>>; }`

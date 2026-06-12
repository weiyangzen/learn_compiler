# Research: sources/rust/tests/ui/associated-types/missing-associated-types.rs

## Purpose
This Rust UI test exercises associated type diagnostics and suggestions in `sources/rust/tests/ui/associated-types/missing-associated-types.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `X`, `Y`, `Z`, `Fine`
- Functions: `main`
- Type aliases: `Foo`, `Bar`, `Baz`, `Bat`, `Bal`
- Associated types: `A`, `B`, `Foo`, `Bar`, `Baz`, `Bat`, `Bal`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::ops::{Add, Sub, Mul, Div};`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for associated type diagnostics and suggestions.
- Relevant language/compiler subsystems: associated type bindings, generic associated types, trait objects.

## Risks
- Trait solver or normalization changes can alter obligation ordering, overflow behavior, or the exact diagnostic site.
- Associated type projection tests are sensitive to false cycles, unconstrained parameters, and differences between definition-time and use-site obligations.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 5 `ERROR` annotations.
- No top-level `//@` directives were detected in this source.
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 13: `//~^ ERROR only auto traits can be used as additional traits in a trait object`
- line 4: `type A;`

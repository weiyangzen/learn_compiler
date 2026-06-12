# Research: sources/rust/tests/ui/assumptions_on_binders/implied_higher_ranked_alias_outlives_assumption.rs

## Purpose
This Rust UI test exercises binder assumptions for alias outlives obligations in `sources/rust/tests/ui/assumptions_on_binders/implied_higher_ranked_alias_outlives_assumption.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Trait`, `InnerBinder`, `OuterBinder`
- Structs: `ImpliedBound`, `ReqTrait`
- Functions: `borrowck_env`, `main`
- Associated types: `Assoc`
- Impl blocks: `impl <'a, 'b, 'c, S> InnerBinder<'a, 'b, 'c> for S where S: Trait<'a, 'b>, <S as Trait<'a, 'b>>::Assoc: 'c`; `impl <'a, 'c, T0, S> OuterBinder<'a, 'c, T0> for S where for<'b> S: InnerBinder<'a, 'b, 'c>,`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- Crate attributes: `#![feature(generic_const_items)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for binder assumptions for alias outlives obligations.
- Harness directives shape compilation: `//@ compile-flags: -Znext-solver -Zassumptions-on-binders`; `//@ check-pass`
- Relevant language/compiler subsystems: associated type bindings, higher-ranked trait bounds, borrow checker interactions, macros, edition/feature gates.

## Risks
- Binder and alias-obligation handling can regress through small changes in implied bounds or higher-ranked normalization.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ compile-flags: -Znext-solver -Zassumptions-on-binders`; `//@ check-pass`
- Feature/attribute gates in source: `#![feature(generic_const_items)]`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 20: `type Assoc;`

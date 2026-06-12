# Research: sources/rust/tests/ui/assumptions_on_binders/alias_outlives.rs

## Purpose
This Rust UI test exercises binder assumptions for alias outlives obligations in `sources/rust/tests/ui/assumptions_on_binders/alias_outlives.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `AliasHaver`, `Trait`
- Structs: `ReqTrait`
- Functions: `borrowck_env_pass`, `borrowck_env_fail`, `main`
- Associated types: `Assoc`
- Impl blocks: `impl <'a, T: 'a> Trait<'a> for T`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Crate attributes: `#![feature(generic_const_items)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for binder assumptions for alias outlives obligations.
- Harness directives shape compilation: `//@ compile-flags: -Znext-solver -Zassumptions-on-binders`
- Relevant language/compiler subsystems: associated type bindings, higher-ranked trait bounds, macros, edition/feature gates.

## Risks
- Binder and alias-obligation handling can regress through small changes in implied bounds or higher-ranked normalization.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 2 `ERROR` annotations.
- Compile directives present: `//@ compile-flags: -Znext-solver -Zassumptions-on-binders`
- Feature/attribute gates in source: `#![feature(generic_const_items)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 26: `//~^ ERROR: unsatisfied lifetime constraint from -Zassumptions-on-binders`
- line 10: `type Assoc;`

# Research: sources/rust/tests/ui/late-bound-lifetimes/downgraded_to_early_through_alias.rs

## Purpose
This file is a focused Rust compiler UI test in the late-bound lifetime UI test area. It exercises `downgraded_to_early_through_alias` under check-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `foo`
- function `main`
- trait `Gats`
- trait `Trait`
- type alias `Assoc`
- type alias `Assoc2`
- type alias `GatsAssoc`
- type alias `GatsAssoc2`
- impl `Gats<'a> for ()`
- impl `Trait for ()`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring, opaque type behavior. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `check-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `check-pass`.
- Source size: 24 lines, 469 bytes; report generated from this file only.

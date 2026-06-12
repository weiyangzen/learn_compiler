# Research: sources/rust/tests/ui/iterators/rsplit-clone.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `rsplit-clone` under check-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: RSplit<T, P> previously required T: Clone in order to be Clone.

## Important APIs/Data Structures
- function `main`
- struct `NotClone`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `check-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `check-pass`.
- Source size: 11 lines, 231 bytes; report generated from this file only.

# Research: sources/rust/tests/ui/late-bound-lifetimes/mismatched_arg_count.rs

## Purpose
This file is a focused Rust compiler UI test in the late-bound lifetime UI test area. It exercises `mismatched_arg_count` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: ensures that we don't ICE when there are too many args supplied to the alias..

## Important APIs/Data Structures
- function `bar`
- function `main`
- trait `Trait`
- type alias `Assoc`
- type alias `Alias`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Source size: 12 lines, 316 bytes; report generated from this file only.

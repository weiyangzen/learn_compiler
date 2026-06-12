# Research: sources/rust/tests/ui/issues/issue-43420-no-over-suggest.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 43420, stored in the issue regression area. It exercises `issue-43420-no-over-suggest` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: check that we substitute type parameters before we suggest anything - otherwise we would suggest function such as `as_slice` for the `&[u16]`..

## Important APIs/Data Structures
- function `foo`
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `foo(&a); //~ ERROR mismatched types`.
- Source size: 9 lines, 259 bytes; report generated from this file only.

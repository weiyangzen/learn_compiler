# Research: sources/rust/tests/ui/keyword/meta-is-not-reserved.rs

## Purpose
This file is a focused Rust compiler UI test in the keyword/parser UI test area. It exercises `meta-is-not-reserved` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Regression test for <https://github.com/rust-lang/rust/issues/61463> A test for the issue where the variable meta is mistakenly treated as a reserved keyword..

## Important APIs/Data Structures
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
- Representative expected errors: `//~^ ERROR cannot find value `meta` in this scope [E0425]`.
- Source size: 7 lines, 262 bytes; report generated from this file only.

# Research: sources/rust/tests/ui/keyword/extern/keyword-extern-as-identifier-type.rs

## Purpose
This file is a focused Rust compiler UI test in the keyword/parser UI test area. It exercises `keyword-extern-as-identifier-type` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `main`
- type alias `A`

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
- Representative expected errors: `type A = extern::foo::bar; //~ ERROR expected type, found keyword `extern``.
- Source size: 3 lines, 89 bytes; report generated from this file only.

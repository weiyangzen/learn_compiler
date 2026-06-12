# Research: sources/rust/tests/ui/keyword/extern/keyword-extern-as-identifier-use.rs

## Purpose
This file is a focused Rust compiler UI test in the keyword/parser UI test area. It exercises `keyword-extern-as-identifier-use` under edition:2015 and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Expected-failure annotations appear on 2 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `use extern::foo`
- `edition:2015`

## Integration Points
- Rust UI harness directives: `edition:2015`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition:2015`.
- Representative expected errors: `use extern::foo; //~ ERROR expected identifier, found keyword `extern`` | `//~| ERROR unresolved import `r#extern``.
- Source size: 5 lines, 159 bytes; report generated from this file only.

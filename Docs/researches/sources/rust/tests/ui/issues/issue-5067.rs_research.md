# Research: sources/rust/tests/ui/issues/issue-5067.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 5067, stored in the issue regression area. It exercises `issue-5067` under edition:2018 and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Tests that repetition matchers cannot match the empty token tree (since that would be ambiguous)..

## Important APIs/Data Structures
- function `main`
- macro `foo`
- macro `make_vec`
- macro `m`
- Crate-level attributes/directives in code: `#![allow(unused_macros)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include macro expansion. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `edition:2018`

## Integration Points
- Rust UI harness directives: `edition:2018`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition:2018`.
- Representative expected errors: `//~^ ERROR repetition matches empty token tree`.
- Source size: 75 lines, 2327 bytes; report generated from this file only.

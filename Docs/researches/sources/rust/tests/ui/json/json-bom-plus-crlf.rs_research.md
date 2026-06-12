# Research: sources/rust/tests/ui/json/json-bom-plus-crlf.rs

## Purpose
This file is a focused Rust compiler UI test in the JSON diagnostic UI test area. It exercises `json-bom-plus-crlf` under compile-flags: --json=diagnostic-short --error-format=json and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: ignore-tidy-cr For easier verifying, the byte offsets in this file should match those.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Expected-failure annotations appear on 2 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `compile-flags: --json=diagnostic-short --error-format=json`

## Integration Points
- Rust UI harness directives: `compile-flags: --json=diagnostic-short --error-format=json`; `reference: input.byte-order-mark`; `reference: input.crlf`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- JSON diagnostic output is sensitive to emitted metadata, color settings, and normalization rules.

## Test/Build Signals
- Harness mode/directives: `compile-flags: --json=diagnostic-short --error-format=json`.
- Representative expected errors: `//~^ ERROR mismatched types` | `//~^^ ERROR mismatched types`.
- Source size: 32 lines, 1000 bytes; report generated from this file only.

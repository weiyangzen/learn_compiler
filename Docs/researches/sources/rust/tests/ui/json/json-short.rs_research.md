# Research: sources/rust/tests/ui/json/json-short.rs

## Purpose
This file is a focused Rust compiler UI test in the JSON diagnostic UI test area. It exercises `json-short` under compile-flags: --json=diagnostic-short --error-format=json and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- No named Rust API surface is central; the test is driven by top-level expressions, attributes, parser input, or expected diagnostics.

## Control Flow
The file is primarily declarative or diagnostic-oriented; the compiler front end processes attributes, items, and expected-error annotations without relying on a rich runtime path. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `compile-flags: --json=diagnostic-short --error-format=json`

## Integration Points
- Rust UI harness directives: `compile-flags: --json=diagnostic-short --error-format=json`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- JSON diagnostic output is sensitive to emitted metadata, color settings, and normalization rules.

## Test/Build Signals
- Harness mode/directives: `compile-flags: --json=diagnostic-short --error-format=json`.
- Representative expected errors: `//~v ERROR `main` function not found in crate `json_short``.
- Source size: 2 lines, 122 bytes; report generated from this file only.

# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2179/one.rs

## Purpose
Regression fixture for a historical rustfmt issue, retaining the source pattern that previously exposed parser or formatting instability.

## Important APIs/Data Structures
Declared Rust items: `fn issue_2179`. Rustfmt option markers: `style_edition: 2015`, `error_on_line_overflow: false`. Fixture metrics: 36 lines, 5 comment/doc lines, 3 macro-call occurrences detected.

## Control Flow
named functions include `issue_2179`; conditional or loop syntax exercises block layout; closures are embedded in expressions or calls.

## Dependencies
macro calls: `trace`, `warn`.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `issue-2179/one.rs`.

## Risks
regression intent may be implicit in the filename, so simplification can remove the bug trigger; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `style_edition: 2015`, `error_on_line_overflow: false`.

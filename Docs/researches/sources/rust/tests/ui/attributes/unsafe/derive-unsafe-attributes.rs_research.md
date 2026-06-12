# Research: sources/rust/tests/ui/attributes/unsafe/derive-unsafe-attributes.rs

## Purpose
This diagnostic UI test exercises validation of unsafe attributes and their diagnostics in `sources/rust/tests/ui/attributes/unsafe/derive-unsafe-attributes.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `Foo`, `Bar`.
Attributes and feature gates: `derive`, `unsafe`.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `^ ERROR: expected identifier, found keyword `unsafe``, `| ERROR: traits in `#[derive(...)]` don't accept arguments`, `| ERROR: expected identifier, found keyword `unsafe``, `| ERROR: cannot find derive macro `r#unsafe` in this scope`, `ERROR: is not an unsafe attribute`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 13 source lines; 0 `async` tokens; 0 `.await` tokens; 2 attribute lines; 7 inline diagnostic markers.

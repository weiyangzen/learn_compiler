# Research: sources/rust/tests/ui/attributes/unsafe/extraneous-unsafe-attributes.rs

## Purpose
This diagnostic UI test exercises validation of unsafe attributes and their diagnostics in `sources/rust/tests/ui/attributes/unsafe/extraneous-unsafe-attributes.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `a`, `b`, `aa`, `bb`, `cc`, `main`, `FOO`, `m`.
Attributes and feature gates: `unsafe`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `ERROR: is not an unsafe attribute`, `^ ERROR: expected identifier, found keyword `unsafe``, `^^ ERROR: invalid predicate `r#unsafe``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `edition: 2024`.

## Integration Points
This file connects to edition-specific parser or lint behavior, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 33 source lines; 0 `async` tokens; 0 `.await` tokens; 8 attribute lines; 10 inline diagnostic markers.

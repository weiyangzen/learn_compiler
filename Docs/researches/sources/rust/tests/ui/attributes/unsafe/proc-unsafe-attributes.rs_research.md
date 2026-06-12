# Research: sources/rust/tests/ui/attributes/unsafe/proc-unsafe-attributes.rs

## Purpose
This diagnostic UI test exercises validation of unsafe attributes and their diagnostics in `sources/rust/tests/ui/attributes/unsafe/proc-unsafe-attributes.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `a`, `b`, `c`, `d`, `e`, `f`, `main`, `pub`.
Attributes and feature gates: `unsafe`, `proc_macro_derive`.

## Control Flow
Observed control-flow and semantic triggers: `unsafe operations or unsafe attributes`.
Inline diagnostics/signals: `^ ERROR: is not an unsafe attribute`, `| ERROR attribute is only usable with crates of the `proc-macro` crate type`, `^ ERROR attribute is only usable with crates of the `proc-macro` crate type`, `| ERROR: expected identifier, found keyword `unsafe``, `| ERROR malformed `proc_macro_derive` attribute input`, `| ERROR: malformed lint attribute input`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 38 source lines; 0 `async` tokens; 0 `.await` tokens; 6 attribute lines; 18 inline diagnostic markers.

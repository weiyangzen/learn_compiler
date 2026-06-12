# Research: sources/rust/tests/ui/attributes/key-value-expansion.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/key-value-expansion.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `S`, `Test`, `bug`, `doc_comment`, `some_macro`.
Attributes and feature gates: `feature`, `rustc_dummy`, `doc`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `loops and control-flow exits`.
Inline diagnostics/signals: `ERROR attribute value must be a literal`, `^ ERROR attribute value must be a literal`.

## Dependencies
Imports and external crates: `key_value_expansion`.
Compile-test directives: `proc-macro: key-value-expansion.rs`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 55 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 3 inline diagnostic markers.

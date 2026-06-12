# Research: sources/rust/tests/ui/attributes/rustc_confusables_assoc_fn.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/rustc_confusables_assoc_fn.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `qux`, `main`, `S`, `impl S`.
Attributes and feature gates: `feature`, `rustc_confusables`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`.
Inline diagnostics/signals: `^ ERROR no associated function or constant named `bar``, `| HELP you might have meant to use `foo``, `^ ERROR no method named `baz``, `| HELP you might have meant to use `qux``.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 22 source lines; 0 `async` tokens; 0 `.await` tokens; 3 attribute lines; 4 inline diagnostic markers.

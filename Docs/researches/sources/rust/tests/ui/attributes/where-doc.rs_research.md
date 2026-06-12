# Research: sources/rust/tests/ui/attributes/where-doc.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/where-doc.rs`. It enables `where_clause_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `test`, `main`.
Attributes and feature gates: `feature`, `allow`, `doc`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR most attributes are not supported in `where` clauses`, `| ERROR `#[doc(alias = "...")]` isn't allowed on where predicate`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 34 source lines; 0 `async` tokens; 0 `.await` tokens; 9 attribute lines; 4 inline diagnostic markers.

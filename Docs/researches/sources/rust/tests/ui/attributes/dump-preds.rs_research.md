# Research: sources/rust/tests/ui/attributes/dump-preds.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/dump-preds.rs`. It enables `rustc_attrs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `Trait`, `Assoc`.
Attributes and feature gates: `feature`, `rustc_dump_predicates`, `rustc_dump_item_bounds`.

## Control Flow
Observed control-flow and semantic triggers: `generic/lifetime constraints`.
Inline diagnostics/signals: `^ ERROR rustc_dump_predicates`, `| ERROR rustc_dump_item_bounds`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: `normalize-stderr: "DefId\(.+?\)" -> "DefId(..)"`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 20 source lines; 0 `async` tokens; 0 `.await` tokens; 4 attribute lines; 3 inline diagnostic markers.

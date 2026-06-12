# Research: sources/rust/tests/ui/attributes/codegen_attr_on_required_trait_method.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/codegen_attr_on_required_trait_method.rs`. It enables `linkage, fn_align`.

## Important APIs/Data Structures
Named items and implementation surfaces: `method1`, `method2`, `method3`, `method4`, `method5`, `main`, `Test`, `methods`.
Attributes and feature gates: `deny`, `feature`, `cold`, `link_section`, `linkage`, `track_caller`, `rustc_align`.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR cannot be used on required trait methods [unused_attributes]`, `| WARN previously accepted`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 24 source lines; 0 `async` tokens; 0 `.await` tokens; 8 attribute lines; 6 inline diagnostic markers.

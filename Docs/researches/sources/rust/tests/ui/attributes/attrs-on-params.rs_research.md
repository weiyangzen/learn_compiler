# Research: sources/rust/tests/ui/attributes/attrs-on-params.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attrs-on-params.rs`.

## Important APIs/Data Structures
Named items and implementation surfaces: `function`, `main`.
Attributes and feature gates: No crate or item attributes are central beyond ordinary Rust syntax.

## Control Flow
Observed control-flow and semantic triggers: The control path is minimal and exists mainly to trigger parsing or type-checking.
Inline diagnostics/signals: `^ ERROR attribute cannot be used on`, `| ERROR allow, cfg, cfg_attr, deny, expect, forbid, and warn are the only allowed built-in attributes`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates.

## Test/Build Signals
Signals visible from the source: 8 source lines; 0 `async` tokens; 0 `.await` tokens; 0 attribute lines; 2 inline diagnostic markers.

# Research: sources/rust/tests/ui/attributes/attribute-on-wrong-item-inline-repr.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/attribute-on-wrong-item-inline-repr.rs`. It enables `stmt_expr_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `main`, `foo`.
Attributes and feature gates: `feature`, `inline`, `repr`.

## Control Flow
Observed control-flow and semantic triggers: `loops and control-flow exits`.
Inline diagnostics/signals: `^^ ERROR attribute cannot be used on`, `^^ ERROR malformed `inline` attribute`, `| ERROR attribute cannot be used on`, `^^ ERROR E0552`, `^^^^ ERROR E0552`, `^^ ERROR malformed `repr` attribute`, `^ ERROR malformed `repr` attribute`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 40 source lines; 0 `async` tokens; 0 `.await` tokens; 7 attribute lines; 9 inline diagnostic markers.

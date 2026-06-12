# Research: sources/rust/tests/ui/attributes/linkage.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/linkage.rs`. It enables `linkage, stmt_expr_attributes`.

## Important APIs/Data Structures
Named items and implementation surfaces: `valid`, `f`, `bar`, `main`, `F`, `InvalidTy`, `A`, `impl F`.
Attributes and feature gates: `feature`, `deny`, `allow`, `linkage`.

## Control Flow
Observed control-flow and semantic triggers: `trait implementations`, `compile-time constants or const generics`.
Inline diagnostics/signals: `ERROR attribute cannot be used on`, `^^^^ ERROR attribute cannot be used on`, `^^ ERROR attribute cannot be used on`.

## Dependencies
Imports and external crates: No external imports are used beyond the Rust prelude and any compiler-provided test harness context.
Compile-test directives: No explicit UI-test directives are present; the file relies on default compile-test behavior.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 42 source lines; 0 `async` tokens; 0 `.await` tokens; 13 attribute lines; 6 inline diagnostic markers.

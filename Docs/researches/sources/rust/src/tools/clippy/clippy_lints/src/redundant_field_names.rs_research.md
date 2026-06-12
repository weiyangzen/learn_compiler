# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_field_names.rs

## Purpose
Implements `REDUNDANT_FIELD_NAMES`, suggesting struct literal shorthand when a field is initialized from a variable with the same name.

## Important APIs/Data Structures
`RedundantFieldNames` stores an `MsrvStack`. The lint inspects AST `ExprKind::Struct` fields and compares non-shorthand field identifiers to single-segment path expressions.

## Control Flow
`check_expr` skips if MSRV lacks field-init shorthand or the expression is from an external macro. It emits a machine-applicable suggestion for fields like `foo: foo` where contexts and identifiers match.

## Dependencies
Uses `clippy_config` MSRV, `clippy_utils` diagnostics, rustc AST struct expressions, lint context source maps, and `extract_msrv_attr`.

## Integration Points
Runs as an early lint and therefore does not depend on type checking. It integrates with Clippy's per-item MSRV attribute extraction.

## Risks
Macro spans and hygiene can make identical textual names refer to different identifiers, so context equality is required. Older MSRVs must not receive shorthand suggestions.

## Test/Build Signals
Tests should cover normal shorthand candidates, fields with arguments/generics, renamed variables, macro expansions, MSRV attributes, and nested struct literals.

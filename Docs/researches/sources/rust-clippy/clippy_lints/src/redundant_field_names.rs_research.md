# Research: sources/rust-clippy/clippy_lints/src/redundant_field_names.rs

## Purpose
This file implements `REDUNDANT_FIELD_NAMES`, which suggests struct literal shorthand when a field is initialized from a local with the same name, such as `Foo { bar: bar }` to `Foo { bar }`.

## Important APIs/Data Structures
`RedundantFieldNames` stores an `MsrvStack`. It inspects AST `ExprKind::Struct` fields and uses field shorthand metadata, path segments, and span contexts to identify safe replacements.

## Control Flow
`check_expr` first checks the field-init-shorthand MSRV and external macro status. For each non-shorthand field, it verifies that the initializer is a single-segment path with no generic args, the path ident equals the field ident, and the field span context matches the field name span. It then suggests replacing the full field with just the identifier.

## Dependencies
The lint depends on `clippy_config`, MSRV utilities, AST expression structures, early lint context, and simple diagnostic suggestions.

## Integration Points
It is an early lint pass and extracts per-item MSRV attributes via `extract_msrv_attr!()`.

## Risks
Most risk is span-related. Macro or context mismatches could make the same textual name refer to generated code, so those are filtered.

## Test/Build Signals
Tests should cover shorthand availability by MSRV, macro-generated fields, generic path initializers, nested paths, same-name locals, and per-item MSRV overrides. Build signals include AST struct-field representation changes.

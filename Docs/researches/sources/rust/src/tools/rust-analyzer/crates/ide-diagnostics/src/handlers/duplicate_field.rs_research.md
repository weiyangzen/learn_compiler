# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/duplicate_field.rs

## Purpose
This handler reports duplicate field names in record expressions and record patterns.

## Important APIs/Data Structures
`duplicate_field` maps `hir::DuplicateField` into a stable rustc hard error `E0062` with message `field specified more than once`.

## Control Flow
The handler constructs a diagnostic at `d.field`, using `new_with_syntax_node_ptr`. There are no local fixes or additional branching.

## Dependencies
It depends on crate diagnostic constructors and HIR's duplicate-field payload.

## Integration Points
HIR performs duplicate detection for both expressions and patterns; this renderer supplies the rustc-compatible error code and display range.

## Risks
This handler only reports known duplicate fields. Unknown fields are expected to fall through to the separate no-such-field diagnostic rather than being reported as duplicates.

## Test/Build Signals
Tests cover duplicate struct and enum-variant fields in literals and patterns, no diagnostic for unique fields, and no duplicate diagnostic for unknown fields.

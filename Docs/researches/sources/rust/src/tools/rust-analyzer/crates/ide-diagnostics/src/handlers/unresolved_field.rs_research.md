# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_field.rs

## Purpose
This handler reports field access on a type where no such field exists and offers fixes for common cases: call a method with the same name, add a missing field to an editable struct, or add a field to a union.

## Important APIs/data structures
It consumes `hir::UnresolvedField<'_>`, uses `Adt::{Struct, Union}`, `HasSource`, `HirDisplay`, `FileRange`, `InFile`, `AssistId`, `SourceChangeBuilder`, `TextEdit`, syntax `FieldList`, `Name`, `Visibility`, `IndentLevel`, and `adjusted_display_range`.

## Control flow
The entry point formats `no field ... on type ...`, adding a suffix when a same-name method exists. `fixes` gathers `method_fix` and `field_fix`. `field_fix` resolves the receiver ADT, checks editability and keyword validity, infers a suggested field type from the invalid expression when possible, and dispatches to struct or union insertion. Struct fixes handle record structs and unit structs; tuple structs are not supported. `record_field_layout` computes comma/newline/indent placement.

## Dependencies
The handler depends on semantic type inference, ADT/module lookup, editable-crate checks, source mapping, and syntax construction helpers.

## Integration points
It emits rustc hard error `E0559`, uses the IDE assist pipeline, and overlaps with unresolved-method behavior through same-name method/field suggestions.

## Risks
Adding fields changes type definitions and visibility; cross-file fixes insert `pub(crate)`. Suggested types can be unknown and fall back to `()`. Numeric field names, tuple structs, non-editable crates, and macros are intentionally limited or suppressed.

## Test/build signals
Tests cover basic missing fields, same-name method suggestions, adding fields to record/unit structs and unions, visibility across modules, no-fix cases for external crates/keywords/tuple structs, and disabled diagnostics scenarios.

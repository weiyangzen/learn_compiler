# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/field.rs

## Purpose
This module completes visibility keywords in tuple and record field-list positions.

## Important APIs/data structures
- `complete_field_list_tuple_variant` handles tuple struct/variant field type positions.
- `complete_field_list_record_variant` handles record field name positions.
- Both emit `pub(crate)`, `pub(super)`, and `pub` snippets.

## Control flow
Tuple-field completion checks that the cursor is not already in a visibility qualifier and that the path context is an unqualified, trivial type path with no macro bang, parent, or type args. Record-field completion checks only that no visibility node is active. Matching contexts receive visibility keyword snippets.

## Dependencies
The module depends on `CompletionContext`, `Completions`, `PathCompletionCtx`, and `Qualified`.

## Integration points
`completions.rs` calls tuple-field completion from type locations classified as tuple fields and record-field completion from `NameKind::RecordField`.

## Risks
The tuple-field gate is intentionally narrow; context-classification drift can suppress visibility completions. The helpers only add visibility keywords and rely on other modules for field names/types.

## Test/build signals
No inline tests are present. Fixture tests should cover tuple structs, tuple variants, record structs, existing visibility qualifiers, and macro/type-argument exclusions.

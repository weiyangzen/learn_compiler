# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_getter_or_setter.rs

## Purpose

This file implements getter, mutable getter, and setter generation assists for struct record fields. It supports both a single field at the cursor and multiple selected fields.

## Important APIs and Data Structures

- Public entry points are `generate_setter`, `generate_getter`, and `generate_getter_mut`.
- `generate_getter_impl` shares getter logic between immutable and mutable getters.
- `RecordFieldInfo` stores field name, field type, generated function name, and target range.
- `AssistInfo` stores the target impl, struct, and requested assist type.
- `AssistType` distinguishes `Get`, `MutGet`, and `Set`.
- `extract_and_parse`, `extract_and_parse_record_fields`, and `parse_record_field` gather selected field metadata.

## Control Flow

Each assist extracts record fields and generated function names. It rejects empty selections and tuple structs. It calls `find_struct_impl` to locate an existing inherent impl while avoiding duplicate methods. The edit path then either appends generated functions to an existing impl or creates a new `impl Struct` block after the struct.

Immutable getters try to use `convert_reference_type` to produce ergonomic return types such as `&str` instead of `&String` when semantic conversions are known. If conversion is unavailable, they return `&FieldType`. Mutable getters return `&mut FieldType` and borrow `&mut self.field`. Setters take `&mut self` plus a field-typed parameter and assign `self.field = field`.

## Dependencies

The file uses syntax AST factories, source-change builder APIs, `FamousDefs`, `TextRange`, and `stdx` helpers. It depends on local utilities `convert_reference_type`, `find_struct_impl`, and `is_selected`.

## Integration Points

The assists are grouped under `"Generate getter/setter"` and use assist ids `generate_getter`, `generate_getter_mut`, and `generate_setter`. Struct visibility is reused for generated method visibility. Snippet support, when available, places the cursor at the last generated method name.

## Risks

The assist applies only to record fields, not tuple fields. Existing-method detection is based on generated function names, so it cannot detect semantically equivalent methods with different names. Reference conversion depends on semantic type resolution and famous definitions; failures fall back to direct references. New impl generation unwraps the struct name, which is safe for normal structs but depends on valid parsed syntax.

## Test and Build Signals

Tests cover single-field getters and mutable getters, snippet and no-snippet behavior, adding to existing impls, multiple selected fields, visibility propagation, generic structs, type conversion cases such as `String` to `str`, unsupported tuple fields, setter generation, and duplicate-method non-applicability.

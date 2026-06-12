# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/items/adt.rs

## Purpose
This file parses algebraic data type items: structs, unions, enums, variants, record fields, tuple fields, visibility/mut restrictions, defaults, discriminants, generics, and where clauses.

## Important APIs and data structures
- `strukt`, `union`, and `enum_` parse the top-level ADT item forms.
- `variant_list` parses enum variant lists and individual variants.
- `record_field_list` parses named fields for structs, unions, and variants.
- `tuple_field_list` parses tuple struct/variant fields.
- `TUPLE_FIELD_FIRST` identifies allowed tuple field starts including attributes and visibility.

## Control flow
Struct/union parsing reads the name and generics, then selects where clause plus body, record fields, unit struct semicolon, or tuple fields depending on tokens and whether the item is a struct. Enum parsing reads name/generics/where clause and requires a variant list. Variant and field loops parse attributes, visibility/restriction modifiers, names, types, optional defaults/discriminants, and comma recovery.

## Dependencies
The module depends on attributes, generic params, expressions for defaults/discriminants, types, visibility helpers, and item recovery helpers from the parent grammar.

## Integration points
`items.rs` dispatches ADT items here. Reparser selection can directly reparse `VARIANT_LIST` and `RECORD_FIELD_LIST`. Expressions use record field parsing separately for record literals, not this file's item fields.

## Risks
Struct/union syntax has divergent allowed bodies; unit and tuple forms only apply to structs. Visibility parsing inside tuple fields has ambiguity with parenthesized types. Mut restriction ordering around `unsafe` is accepted flexibly while language design may still evolve. Defaults and discriminants delegate to expression parsing and can affect recovery.

## Test/build signals
Inline tests cover struct/union/enum forms, tuple and record fields, defaults, restrictions, variants, and recovery. ADT parser fixtures and reparser tests for field/variant lists are the main validation signals.

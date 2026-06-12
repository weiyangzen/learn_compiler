# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/record.rs

## Purpose
This file tests record literal and record pattern field completions. It covers structs, enum variants with record fields, macros, functional update syntax, union literals, rest patterns, and keyword spacing around visibility in record fields.

## Important APIs/data structures
The tests use `expect_test::expect`, `crate::tests::check`, and `super::check_edit`. Fixtures exercise record structs, record enum variants, unions, default-like functional update syntax (`..base`), record pattern rest syntax (`..`), and field completion entries.

## Control flow
Tests place `$0` inside record literal braces, record pattern braces, enum variant record forms, macro invocations, or functional update positions. Snapshot tests compare suggested fields or expressions; edit tests assert exact insertion for selected field/update candidates and visibility keyword spacing.

## Dependencies
The file depends on expected-type inference, record-field lookup, enum variant resolution, field visibility, macro expansion, parser recovery for `..` update syntax, and completion edit logic. Union-specific tests rely on semantic rules that differ from ordinary structs.

## Integration points
Record completion connects syntax context analysis with semantic field discovery. It is used in editors when constructing struct literals, matching/destructuring records, completing enum variant fields, and adding functional updates.

## Risks
Functional update syntax has ambiguous dot states (`.`, `..`, existing update), so parser recovery changes can alter completion availability. Union rules are special because only one field is allowed in a union literal. Pattern and literal contexts share syntax but need different candidate behavior, especially around rest patterns and private fields.

## Test/build signals
Focused tests include `without_default_impl`, `record_pattern_field`, `record_pattern_field_enum`, `pattern_enum_variant`, macro field tests, `in_functional_update`, `functional_update_no_dot`, `functional_update_one_dot`, `functional_update_exist_update`, `functional_update_fields_completion`, `empty_union_literal`, `record_pattern_field_with_rest_pat`, `dont_suggest_additional_union_fields`, and `add_space_after_vis_kw`.

# Research: sources/rust/library/compiler-builtins/crates/libm-macros/src/parse.rs

## Purpose

This module parses the custom field syntax accepted by `for_each_function!` into a structured representation suitable for validation and expansion.

## Important APIs/Data Structures

`Invocation` owns a punctuated list of `Mapping` values. `StructuredInput` contains parsed fields such as `callback`, `emit_types`, `skip`, `only`, `attributes`, `extra`, and `fn_extra`. `AttributeMap` associates outer attributes with function-name arrays.

## Control Flow

`StructuredInput::from_fields` removes expected fields from the mapping vector, errors on leftovers, parses optional arrays and booleans, parses attribute arrays into `AttributeMap`, and converts `fn_extra` from a restricted `match MACRO_FN_NAME` expression. Helper parsers handle identifier arrays, identifier-or-array, expression arrays, and pipe-separated identifier patterns.

## Dependencies

Dependencies are `proc_macro2::Span`, `quote::ToTokens`, `syn` parsing primitives, attributes, expressions, match arms, literals, and a `BTreeMap` for deterministic `fn_extra` storage.

## Integration Points

The parsed structure feeds `lib.rs::validate` and `lib.rs::expand`; all user-facing syntax errors for malformed macro fields originate here before operation-specific checks run.

## Risks

The parser intentionally supports only a small syntax subset. Match guards, attributes on match arms, non-identifier match targets, duplicate keys, and unknown fields are rejected. Any future macro syntax must be added here and in validation together.

## Test/Build Signals

Coverage comes through `tests/basic.rs`, which exercises basic invocations, `only`, `emit_types`, `skip_f16_f128`, and group-based `fn_extra` expansion.

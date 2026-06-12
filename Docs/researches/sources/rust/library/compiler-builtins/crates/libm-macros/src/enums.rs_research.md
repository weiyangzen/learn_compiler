# Research: sources/rust/library/compiler-builtins/crates/libm-macros/src/enums.rs

## Purpose

This module implements the attribute macros that populate empty enums with function identifiers and base-name identifiers derived from the shared API list.

## Important APIs/Data Structures

`function_enum` takes an empty `ItemEnum` plus a single base-name enum identifier and emits variants, `ALL`, `as_str`, `from_str`, and `base_name`. `base_name_enum` emits unique base-name variants plus `as_str`. `expect_empty_enum` validates that user input contains no variants.

## Control Flow

`function_enum` parses the attribute token stream, walks `ALL_OPERATIONS`, converts function names and base names to UpperCamelCase, appends unit variants, and emits match arms for string and base-name lookups. `base_name_enum` collects all base names, sorts and deduplicates them, then appends variants and stringification arms.

## Dependencies

Dependencies are `api-list-common::ALL_OPERATIONS` via the parent module, `base_name` from `src/lib.rs`, `heck::ToUpperCamelCase`, `proc_macro2`, `quote`, and `syn` enum/variant AST types.

## Integration Points

The generated enums are used by tests and libm-test domain/operation code to refer to operations without stringly typed matching.

## Risks

The macros assume empty input enums and valid Rust identifiers after UpperCamelCase conversion. Base-name normalization must stay aligned with the function-list generator and Python updater or enum variants can drift.

## Test/Build Signals

The `tests/enum.rs` integration test checks string conversion, reverse lookup, and base-name mapping. Full macro builds also validate the expanded enum syntax.

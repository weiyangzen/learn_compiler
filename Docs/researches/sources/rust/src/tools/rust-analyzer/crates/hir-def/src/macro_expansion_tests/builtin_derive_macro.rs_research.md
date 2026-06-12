# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/builtin_derive_macro.rs

## Purpose
`builtin_derive_macro.rs` tests rust-analyzer's builtin derive macro expansion behavior. It verifies generated impls, cfg filtering, generic handling, error reporting, and special derives such as `CoercePointee`.

## Important APIs and Data Structures
Tests use `expect_test::expect` and helpers `check` and `check_errors` from `macro_expansion_tests`. The fixture strings often enable minicore capabilities such as `derive`, `copy`, `clone`, `default`, `fmt`, `hash`, `ord`, `eq`, and `coerce_pointee`.

The file covers derives for `Copy`, `Clone`, `Default`, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Hash`, `Debug`, and `CoercePointee`, plus union derive rejection and enum default validation.

## Control Flow
Each `check` test builds a fixture, expands macros through the test database, and compares full expanded source to an expect block. `check_errors` verifies expansion diagnostics and their source ranges. The tests exercise derive expansion over structs, enums, unions, type params, const generics, lifetimes, associated types, where clauses, cfg-disabled fields/variants, and `#[default]` selection.

## Dependencies
The file depends on the shared macro expansion test harness and builtin derive implementation from `hir_expand` through `hir-def` integration. It also depends on minicore fixture support to synthesize core traits and derive macro names.

## Integration Points
These tests validate integration between name resolution, lang/core item lookup, derive macro invocation recording, cfg filtering, AST-to-token conversion, and pretty-printed expanded output. `lang_item.rs` fallback derive macro fields and `item_scope` derive invocation tracking are both relevant to these expectations.

## Risks
Expected expansions are verbose and formatting-sensitive. Derive code must avoid adding incorrect bounds, must skip cfg-disabled members, and must report meaningful errors for unsupported unions or malformed `CoercePointee` targets. Generic parameter ordering and where-clause preservation are easy regression points.

## Test/Build Signals
The file itself is a direct regression suite under `#[cfg(test)]`. Failures indicate builtin derive expansion, cfg evaluation, error ranges, or expected text formatting changed.

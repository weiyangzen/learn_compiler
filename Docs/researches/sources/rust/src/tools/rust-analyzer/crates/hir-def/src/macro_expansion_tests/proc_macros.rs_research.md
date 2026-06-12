# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/proc_macros.rs

## Purpose

`proc_macros.rs` tests user-defined procedural macro expansion behavior through in-memory fixture macros. It focuses on attribute macro censoring, derive censoring, cfg handling, doc desugaring, helper attributes, syntax completion tolerance, and span mapping around proc macro expansion.

## Important APIs and Data Structures

- Uses `check` for expansion snapshots and `check_errors` for expected absence of expansion errors.
- Fixtures use `//- proc_macros: ...` metadata to request hard-coded proc macro implementations from `TestDB`.
- Important tests include `attribute_macro_attr_censoring`, `derive_censoring`, `attribute_macro_syntax_completion_1/2`, `macro_rules_in_attr`, `float_parsing_panic`, `float_attribute_mapping`, `attribute_macro_doc_desugaring`, `cfg_evaluated_before_attr_macros`, `derive_helpers_are_ignored`, and `attribute_macro_stripping_with_cfg`.

## Control Flow

Each test builds a source fixture with proc macro imports or qualified proc macro paths, then lets the shared harness compute the def map and expand applicable macro calls. Attribute and derive macro tests assert that the expansion input has the correct active attributes removed or retained. Syntax-completion tests use an identity macro that parses its input and therefore validate that incomplete method-call syntax can still be processed by the test expander.

## Dependencies

Direct dependencies are `expect_test` and `macro_expansion_tests::{check, check_errors}`. The tests depend indirectly on proc macro fixture support in `TestDB`, `hir_expand::proc_macro`, name resolution for proc macro paths, attribute lowering/censoring, cfg/cfg_attr evaluation, doc comment desugaring, and span map rendering.

## Integration Points

This file validates the integration between proc macro name resolution, `DefCollector` attribute handling, derive helper scope, the syntax bridge, and macro expansion snapshots. It is especially relevant for IDE behavior because unresolved or disabled proc macros must not erase useful source structure.

## Risks

Attribute censoring is subtle: expanding one attribute must hide earlier active attributes without hiding inert attributes that should be part of macro input. Derive helper handling can accidentally make helper attributes visible as real attribute macros. Span snapshots are brittle but catch important source mapping regressions around floats and token spacing.

## Test and Build Signals

Run `cargo test -p hir-def macro_expansion_tests::proc_macros` or an equivalent filtered rust-analyzer test. Passing results show that configured in-memory proc macros expand, cfg-disabled attributes are stripped before macro input, doc comments lower correctly, and disabled helper attributes do not trigger extra expansion.

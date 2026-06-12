# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/tests/macros.rs

## Purpose

This file is the main macro name-resolution test suite. It covers `macro_rules!`, `pub macro`, macro-use preludes, `$crate`, derives, builtin derives, eager macros such as include-like expansion, proc macro collection, macro subnamespaces, and mixed-style macro definitions.

## Important APIs and data structures

The tests use `check`, `compute_crate_def_map`, `TestDB::with_files`, `crate_def_map`, module scopes, exported derive data, and `expect!` snapshots. They exercise `MacroId`, `MacroSubNs`, proc macro definitions, builtin derive implementation storage, macro-use prelude maps, and `DefMap` fixed-point expansion.

## Control flow

Most tests create fixture crates with macro definitions and invocations, then assert the dumped def map. Some tests inspect the def map directly to count builtin derive implementations or exported derive helpers. The suite progresses from simple visibility and fixed-point expansion to cross-crate macro-use imports, textual legacy macro scoping, path-qualified macros, `$crate` resolution, derive helper attributes, recursion overflow, and macro-generated macros/modules.

## Dependencies

The file depends on the nameres test harness, fixture infrastructure, macro expansion crates through `hir-expand`, proc macro declaration parsing, builtin derive support, and `DefMap` collection. It also uses `span::Edition` when asserting displayed helper attributes.

## Integration points

Macro resolution integrates item collection, path resolution, fixed-point loops, extern crate imports, macro-use preludes, derive expansion, proc macro metadata, and subnamespace filtering for bang/attr/derive macros. These tests are the main safety net for that integration.

## Risks

Macro resolution can easily regress through ordering changes: textual scopes differ from path scopes, macro-use preludes have precedence rules, and unresolved attributes must not hang def-map collection. Recursive or mutually recursive macros must be bounded. Proc macro censoring and subnamespace filtering are also sensitive because the same textual name can exist as multiple macro kinds.

## Test/build signals

Run `nameres::tests::macros`. High-signal tests include `unexpanded_macro_should_expand_by_fixedpoint_loop`, `macro_rules_from_other_crates_are_visible_with_macro_use`, `plain_macros_are_legacy_textual_scoped`, `$crate` tests, derive helper tests, `macro_expansion_overflow`, `resolves_proc_macros`, `macro_use_imports_all_macro_types`, `macro_sub_namespace`, and mixed-style attr/derive tests.

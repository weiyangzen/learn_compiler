# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/tests/globs.rs

## Purpose

This file tests glob import behavior in name resolution. It focuses on how `use module::*` populates scopes, how privacy affects globbed names, how globs interact across crates, and how collisions or shadowing are represented in `DefMap` dumps.

## Important APIs and data structures

The file uses the parent module's `check` helper and `expect!` snapshots. Test names document the behavioral surface: `glob_1`, `glob_2`, privacy tests, cross-crate glob tests, enum glob tests, shadowed definitions, visibility collision checks, and regressions for previously reported issues.

## Control flow

Each test supplies a small fixture with modules, imports, and expected dumped names. The helper builds the fixture database, resolves the crate def map, dumps module scopes, and compares whether names were imported as `glob`, remained private, collided, or were ignored.

Several tests arrange order-sensitive cases where a direct definition and glob import share a name, or where a later import can upgrade visibility. Enum glob tests verify that variants from enum namespaces enter both type/value namespaces when appropriate.

## Dependencies

The tests depend on the shared nameres test harness, `expect-test`, fixture parsing, and def-map dump formatting. They exercise implementation in `nameres/path_resolution.rs`, import resolution, item-scope visibility merging, `PerNs`, and `Visibility::max`/`min` behavior.

## Integration points

Glob imports are a central integration point between item collection, visibility filtering, import fixed-point iteration, enum variant handling, and cross-crate public API exposure. These tests also guard how private items from dependencies are hidden and how same-crate private items can still be visible from child modules.

## Risks

Glob behavior is prone to subtle regressions because import order, namespace separation, and visibility upgrades all interact. A change that fixes one namespace can accidentally overwrite another namespace or expose private cross-crate items. Snapshot-only assertions also depend on `DefMap::dump` preserving enough detail to reveal collision state.

## Test/build signals

Run the `nameres::tests::globs` tests in the `hir-def` test suite. Cov-marked cases include `glob_across_crates`, `glob_enum`, `glob_enum_group`, and `import_shadowed`. Regression tests `regression_18308` and `regression_18580` are useful signals for known edge cases.

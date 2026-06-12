# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/tests/mod_resolution.rs

## Purpose

This file tests module file discovery and module path resolution. It verifies normal `mod foo;` loading, nested out-of-line modules, `#[path]` attributes, raw identifiers, inline modules, relative paths, Windows separators, circular modules, cfg-filtered module files, and imports involving trait items.

## Important APIs and data structures

The file uses the parent `check` and `compute_crate_def_map` helpers with `expect!` snapshots. It exercises `ModuleSource`, module origins, fixture file paths, `DefMap` module trees, import resolution, cfg evaluation, and path attribute lowering.

## Control flow

Each test defines a virtual file tree in the fixture and asserts the resolved module tree dump. Many tests vary the same pattern by changing crate root location, inline module nesting, `#[path]` value, or parent module filename. Circular module tests use direct def-map computation to ensure collection terminates. Trait item import tests check how imports from trait namespaces behave within the same crate or a dependency.

## Dependencies

These tests depend on fixture source roots, module discovery logic, item tree lowering for `mod` declarations and `#[path]`, cfg filtering, path resolution, and def-map dump formatting. Some cases also depend on macro resolution because trait item fixtures include macro definitions.

## Integration points

Module resolution is the foundation for def-map collection. These tests connect filesystem-style path rules to module IDs, module parents, visibility, import resolution, and absolute path behavior. They also guard rust-analyzer-specific behavior for broken modules and invalid imports so analysis remains resilient on incomplete code.

## Risks

`#[path]` rules are context-sensitive: crate root, `mod.rs`, non-root files, and inline module nesting all change the base path. Cross-platform separators and empty/outside-root paths can cause portability regressions. Circular modules must not recurse indefinitely. Trait item imports are noted by implementation comments as incomplete, so their snapshots are important when changing import behavior.

## Test/build signals

Run `nameres::tests::mod_resolution`. High-signal tests include broken module handling, non-standard filenames, raw modules, the many `module_resolution_*path*` tests, circular modules, absolute path ignoring local modules, cfg in module files, invalid imports, and trait item import scenarios.

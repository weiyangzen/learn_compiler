# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/tests.rs

## Purpose

This file is the top-level name-resolution test module. It wires submodules for globs, imports, incremental behavior, macros, and module resolution, and defines shared helpers that render a fixture's `DefMap` for snapshot assertions.

## Important APIs and data structures

- `compute_crate_def_map` builds a `TestDB` from a rust-analyzer fixture, fetches the test crate, and passes its `DefMap` to a callback.
- `render_crate_def_map` returns `crate_def_map(...).dump(&db)`.
- `check` compares the dumped def map against an `expect_test::Expect`.
- The tests exercise `DefMap`, `crate_def_map`, `TestDB::with_files`, fixture directives, and `expect!` snapshots.

## Control flow

Each test provides one or more fixture files with `//- /path.rs` headers, optional crate metadata, dependencies, editions, cfg flags, and minicore directives. The helper constructs the database, resolves the selected crate's def map, dumps visible names by module, and compares the output with the inline snapshot. Some tests use `cov_mark::check!` to ensure specific resolver branches executed.

## Dependencies

This test module depends on `expect-test`, `test_fixture::WithFixture`, `crate::test_db::TestDB`, and `crate::nameres::{DefMap, crate_def_map}`. It also depends indirectly on source-root, crate-graph, cfg, prelude, import, extern-crate, and macro expansion support configured by the fixture parser.

## Integration points

The tests cover broad def-map integration: module items, `use` trees, re-exports, enum variants, edition 2015 import semantics, extern crate renames/reexports, `#[macro_use] extern crate self`, prelude selection, cfg-filtered items, underscore imports, crate aliases, and visibility of extern-crate items. The submodules imported at the top provide more focused suites.

## Risks

These are snapshot tests, so the expected text format must change together with intentional changes to `DefMap::dump`. Because many tests assert only the final dumped scope, they can miss intermediate fixed-point churn unless paired with cov-marks or incremental tests. Fixture metadata must accurately model rustc behavior; incorrect fixture setup can make a resolver change look correct for the wrong reason.

## Test/build signals

Running the `hir-def` nameres tests validates this file. High-signal tests include `crate_def_map_smoke_test`, `edition_2015_imports`, `extern_crate_reexport`, `edition_specific_preludes`, `cfg_test`, `infer_multiple_namespace`, `underscore_pub_crate_reexport`, `non_prelude_deps`, and `braced_supers_in_use_tree`.

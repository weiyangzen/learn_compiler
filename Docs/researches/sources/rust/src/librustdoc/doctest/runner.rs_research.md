# Research: sources/rust/src/librustdoc/doctest/runner.rs

## Purpose
This file builds and runs merged doctest bundles. It aggregates compatible doctests into one generated library plus a generated test runner so multiple doctests can be compiled together while retaining per-test libtest descriptors.

## Important APIs/data structures
- `DocTestRunner` stores deduplicated crate/global attrs, generated module ids, generated bundle code, generated runner descriptors, color support, and test count.
- `DocTestRunner::add_test` adds one builder/scraped pair to the merged bundle unless target-specific ignore applies.
- `DocTestRunner::run_merged_tests` generates the bundle/runner source and delegates compilation/execution to `run_test`.
- `generate_mergeable_doctest` writes one doctest module and one test descriptor module, returning the generated test id.

## Control flow
Each non-ignored test contributes crate attributes, global attributes, a module containing crates/maybe-crate-attrs and either its own main or a generated main, plus a `__main_fn` adapter. Ignored tests produce an empty module but still have a descriptor. `run_merged_tests` creates a runner requiring `test` and rustc internal features, wires `RUSTDOC_DOCTEST_BIN_PATH` and `RUSTDOC_DOCTEST_RUN_NB_TEST` behavior, embeds libtest arguments, and calls `run_test` with `merged_test_code` set.

## Dependencies
The file depends on doctest core types (`DocTestBuilder`, `ScrapedDocTest`, `RunnableDocTest`, `IndividualTestOptions`, `run_test`, `TestFailure`), markdown `LangString`/`Ignore`, `Edition`, and `FxIndexSet`.

## Integration points
`doctest::run_tests` creates a `DocTestRunner` per merge key and falls back to standalone tests if auto-merged compilation fails. `run_test` has a special branch for `merged_test_code`: it first builds the bundle, then builds a test runner with `RUSTC_BOOTSTRAP=1` and links the bundle as `doctest_bundle_<edition>`.

## Risks
Merged tests must preserve behavior of standalone doctests while sharing a compilation unit. Crate/global attributes are deduplicated, which can affect ordering-sensitive or duplicate-sensitive attributes. Ignored and `no_run` tests must still produce correct descriptors. The generated runner relies on unstable/internal features and environment-variable control flow, so changes here can break execution without changing collection.

## Test/build signals
Signals come from doctest merge mode tests, doctest execution tests using `--merge-doctests`, and build coverage for generated code that references `test`, `rustc_main`, and doctest bundle linkage.

# Research: sources/rust/src/librustdoc/doctest/tests.rs

## Purpose
This file provides unit tests for doctest source generation and extracted doctest JSON behavior. It validates how raw snippets are wrapped, how crate and global attributes are placed, when extern crates are injected, and how extraction represents wrapper metadata or syntax errors.

## Important APIs/data structures
- `make_test` is a local helper around `BuildDocTestBuilder` and `generate_unique_doctest`.
- `default_global_opts` builds minimal `GlobalTestOptions`.
- Test functions cover basic wrapping, crate-name injection, `no_crate_inject`, `std` handling, explicit extern crates, doc-test attributes, crate attributes, main detection, result-returning snippets, named wrappers, extra indent spaces, comments/inner attributes, and extracted doctest fields.
- `get_extracted_doctests` builds an `ExtractedDocTests` fixture with a default `LangString`.

## Control flow
Each test feeds a snippet into `make_test`, compares the complete generated source string plus line offset, and therefore checks both source classification and final wrapper generation. Extraction tests call `ExtractedDocTests::add_test_with_edition` and inspect the resulting vector for wrapper presence or syntax-error absence.

## Dependencies
The file depends on parent doctest modules, `doctest/extracted.rs`, `BuildDocTestBuilder`, `GlobalTestOptions`, `ScrapedDocTest`, markdown `LangString`, `Edition`, and synthetic `FileName`/`DUMMY_SP`.

## Integration points
These tests directly protect `doctest/make.rs` and `doctest/extracted.rs`, which are used by both normal doctest execution and doctest JSON extraction. They also indirectly document compatibility behavior that `runner.rs` and `doctest.rs` rely on.

## Risks
The tests compare exact generated strings, so benign formatting changes can require test updates. They focus on generation/extraction, not actual rustc compilation or process execution. Some historical compatibility cases are encoded as comments and expected strings, so changing behavior requires careful compatibility review.

## Test/build signals
This file is itself the local unit-test signal. It should be run with rustdoc/librustdoc unit tests and supplemented by integration doctest suites for compile/run behavior.

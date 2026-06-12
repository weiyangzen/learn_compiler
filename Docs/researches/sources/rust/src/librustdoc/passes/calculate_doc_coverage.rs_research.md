# Research: sources/rust/src/librustdoc/passes/calculate_doc_coverage.rs

## Purpose

This pass computes documentation and example coverage for `--show-coverage`. It counts local documented items and doc-code examples per source file and prints either a table or JSON summary.

## Important APIs and Data Structures

- `CALCULATE_DOC_COVERAGE` is the pass descriptor.
- `ItemCount` stores `total`, `with_docs`, `total_examples`, and `with_examples`; it supports counting, percentages, subtraction, addition, and serialization.
- `CoverageCalculator` is a `DocVisitor` holding a `BTreeMap<FileName, ItemCount>` and mutable `DocContext`.
- `limit_filename_len`, `to_json`, and `print_results` format output.

## Control Flow

The pass constructs a visitor, walks the crate, then prints results. Each visited local, non-stripped, countable item is checked for doc strings and testable Rust code blocks. The pass uses `MISSING_DOCS` lint level information and tuple-field exceptions to decide whether missing docs should count against totals. Counts are grouped by the item's source filename.

## Dependencies

This file depends on `clean`, `DocContext`, `DocVisitor`, rustc HIR nodes, `MISSING_DOCS`, lint level sources, source filenames/remapping, serde, and markdown code-block scanning. It shares `Tests` and `should_have_doc_example` with the doctest visibility pass.

## Integration Points

- `core::run_global_ctxt` can run this pass when coverage is requested, after which `lib.rs` exits before rendering docs.
- `check_doc_test_visibility` provides the policy for which items should have examples.
- The output format flag determines JSON versus table output.

## Risks

Coverage is policy-sensitive: it intentionally skips non-local items, stripped items, imports, extern crates, and trait impls. It unwraps a local HIR ID after checking `item_id.is_local`, so fake local IDs would be risky. The filename truncation uses character indices to avoid byte-boundary bugs but still hides leading path context.

## Test and Build Signals

Coverage UI tests should validate table/JSON output, missing-docs lint interactions, tuple struct/variant field exceptions, and doc example counts. Build failures catch rustc HIR or lint API changes.

# Research: sources/rust/src/tools/clippy/clippy_lints/src/cargo/feature_name.rs

## Purpose
This file checks Cargo feature names for negative prefixes (`no-`, `not-`, and underscore variants) and redundant wording (`use-`, `with-`, `-support`, and underscore variants).

## Important APIs/data structures
The main function is `pub(super) fn check(cx, metadata)`. Static `PREFIXES` and `SUFFIXES` hold sorted marker strings. `lint` chooses either `NEGATIVE_FEATURE_NAMES` or `REDUNDANT_FEATURE_NAMES` and emits a help message with the proposed renamed feature. A unit test verifies the required sort order.

## Control flow
For each package, the feature keys are collected and sorted. The code uses `partition_point` over the sorted prefix list to find the most plausible prefix and a reverse-byte comparison over suffixes for suffix lookup. Each match emits a help diagnostic with the marker stripped from the name.

## Dependencies
The file depends on `cargo_metadata::Metadata`, rustc `LateContext` and `DUMMY_SP`, and Clippy diagnostics. It relies on standard string sorting behavior and byte-wise reverse comparisons.

## Integration points
`cargo/mod.rs` calls this after no-dependency cargo metadata is available. The lint IDs themselves are declared in the cargo module.

## Risks
The binary-search approach depends on `PREFIXES` and `SUFFIXES` remaining sorted in the exact order expected; the local unit test protects that. Suggestions are name-only and cannot update references to the feature elsewhere.

## Test/build signals
Signals include the local `test_prefixes_sorted` unit test plus UI tests for negative prefixes, redundant prefixes, redundant suffixes, underscore variants, multiple packages, and no false positives for ordinary names.

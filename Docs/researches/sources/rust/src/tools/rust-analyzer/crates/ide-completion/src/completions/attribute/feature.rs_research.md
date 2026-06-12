# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute/feature.rs

## Purpose
This module completes feature names inside `#![feature(...)]`.

## Important APIs/data structures
- `complete_feature` is the entry point.
- It iterates generated `FEATURES`, whose entries are `Lint` records containing labels and descriptions.

## Control flow
For each known feature, the function checks whether an existing path in the attribute already has the same single-segment name. New features are emitted as attribute completion items with borrowed documentation from the generated metadata.

## Dependencies
It depends on generated lint/feature metadata from `ide_db::generated::lints`, syntax paths, and shared completion context/item types.

## Integration points
`attribute.rs` invokes this for `feature` known-attribute inputs. It provides the feature-specific side of crate-level inner attribute completion.

## Risks
The completion list is only as current as the generated `FEATURES` metadata. Duplicate filtering only handles single-name paths, which is appropriate for feature flags but assumes no qualified feature syntax.

## Test/build signals
No inline tests are present. Build validates generated metadata availability; completion tests should cover docs and duplicate filtering.

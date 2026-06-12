# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/feature_docs.rs

## Purpose
This generator builds feature documentation from tagged comments across rust-analyzer crates.

## Important APIs/Data Structures
`Feature` stores id, source `Location`, and documentation text. `is_valid_feature_name` validates title-style capitalization while allowing small words `to` and `and` in lowercase.

## Control Flow
`generate` collects features and skips writing in check mode. Outside check mode it renders markdown and writes `docs/book/src/features_generated.md`. Collection scans all Rust files under `crates`.

## Dependencies
It depends on shared codegen helpers, `project_root`, `util::list_rust_files`, filesystem I/O, and formatting.

## Integration Points
Feature comments in code become user-facing book content. Source links point back to the code locations that define the feature docs.

## Risks
Check mode does not validate generated docs freshness. The capitalization rule can reject otherwise valid titles, requiring comments to follow documentation style conventions.

## Test/Build Signals
There is no inline test. Run `cargo xtask codegen feature-docs` to generate and validate output manually.

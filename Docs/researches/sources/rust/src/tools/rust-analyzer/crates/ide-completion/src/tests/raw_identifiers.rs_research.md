# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/raw_identifiers.rs

## Purpose
This file tests completion edit behavior for identifiers that are keywords in some Rust editions, specifically ensuring raw identifier spelling is inserted only when required by the consumer crate edition.

## Important APIs/data structures
The helper uses `base_db::SourceDatabase`, `expect_test::{Expect, expect}`, and `itertools::Itertools`. It calls `completion_list_with_config_raw(TEST_CONFIG, fixture, true, None)` and `position` from the test harness. The edit is applied directly to the source text, and `Itertools::exactly_one` enforces that each fixture has one completion candidate.

## Control flow
The local `check` helper computes raw completion items, extracts the single completion, applies its `text_edit` to the in-memory file text, and compares the final source to an expected snapshot. The two tests vary provider and consumer crate editions across 2015 and 2018 while completing `dyn`.

## Dependencies
The file depends on fixture crate metadata for editions, completion edit construction, raw identifier escaping logic, source database text retrieval, and text edit application. It also relies on the completion list containing exactly one applicable item for the scenario.

## Integration points
Raw identifier handling integrates symbol resolution across crates with edition-aware insertion. This matters when an item named like a keyword is exported by an older edition crate or written as `r#keyword` in a newer one, and a consuming crate needs a syntactically valid completion.

## Risks
Incorrect edition selection can either insert `r#` unnecessarily in old editions or omit it in new editions, producing invalid code. Because the helper applies the actual edit instead of snapshotting labels, it catches insertion regressions but is intentionally narrow. The `exactly_one` assertion can fail if unrelated candidates are introduced.

## Test/build signals
The two direct signals are `keyword_since_edition_completes_without_raw_on_old_edition` and `keyword_since_edition_completes_with_raw_on_new_edition`. They should be run with the `ide-completion` test suite after changes to keyword classification, edition handling, or completion text edits.

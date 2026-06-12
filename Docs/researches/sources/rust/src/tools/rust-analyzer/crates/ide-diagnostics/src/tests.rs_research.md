# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/tests.rs

## Purpose
This file is the shared test harness for the `ide-diagnostics` crate. It provides fixture helpers that assert diagnostics, quick fixes, disabled-code behavior, and broad minicore cleanliness without duplicating database setup in every diagnostic handler test.

## Important APIs/data structures
The main helper APIs are `check_fix`, `check_fixes`, `check_fix_with_disabled`, `check_fixes_unordered`, `check_has_fix`, `check_no_fix`, `check_diagnostics`, `check_diagnostics_with_disabled`, and `check_diagnostics_with_config`. They use `RootDatabase::with_position`, `RootDatabase::with_many_files`, `AssistResolveStrategy::All`, `DiagnosticsConfig::test_sample`, `ExprFillDefaultMode::Default`, `extract_annotations`, and `assert_eq_text`. `MiniCore` is used for a broad smoke test over standard-library-like fixture slices.

## Control flow
Fix helpers parse a cursor fixture, run `full_diagnostics`, select a diagnostic/fix, apply its `SourceChange` edits and snippet edits to the target file text, assert the fix target touches the cursor, and compare the resulting file against the expected fixture. Diagnostic helpers run diagnostics for all files in a fixture, map each diagnostic to an annotation string including fix lightbulb marker and severity label, sort/deduplicate results, and compare them against inline annotations. The disabled-diagnostic test toggles `E0583` and verifies diagnostics disappear. The minicore smoke test iterates available minicore flags, disables a small set of expected noisy diagnostics, and asserts no unexpected annotations.

## Dependencies
The harness depends on `hir::attach_db` and `setup_tracing`, `ide_db::RootDatabase`, source database access, line indexing, assists, and expression fill modes. It uses `test_fixture::WithFixture` for annotated fixture parsing, `test_utils` for minicore and annotation extraction, `itertools::Itertools` for grouping, and local crate APIs from `super::full_diagnostics`.

## Integration points
Diagnostic handler tests call these helpers to validate behavior through the real public diagnostic API rather than handler internals. The helpers encode the expected annotation text format used across the crate. `mod overly_long_real_world_cases` plugs in large regression fixtures that reuse `check_diagnostics_with_disabled`.

## Risks
Several helpers pop or search diagnostics in ways that assume deterministic ordering or unique applicable fixes. The diagnostic comparison deduplicates actual diagnostics because includes can report duplicates, which may hide some duplicate-reporting regressions. The no-fix helper only checks the final popped diagnostic. Broad minicore smoke tests are skipped when slow tests are disabled, so they may not run in every CI configuration.

## Test/build signals
This file is itself test-only. Signal quality comes from successful execution of crate tests that call these helpers, the explicit `test_disabled_diagnostics` test, and `minicore_smoke_test` when slow tests run. Fixture comparison failures report false negatives and false positives with line/column data.

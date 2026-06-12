# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/tests.rs

## Purpose
This file is the main regression suite for rust-analyzer structural search and replace (SSR). It exercises query parsing, search-only matching, edit generation, macro-expansion behavior, semantic path matching, selections, whitespace preservation, and type/method resolution edge cases.

## Important APIs/Data Structures
- Test helpers build `RootDatabase`, `FilePosition`, and optional `FileRange` selections from fixture text via `single_file`.
- `assert_ssr_transform` and `assert_ssr_transforms` add parsed `SsrRule`s to `MatchFinder`, apply returned edits, and compare with `expect_test`.
- `assert_matches`, `assert_no_match`, and `assert_match_failure_reason` drive `MatchFinder::add_search_pattern`, `matches`, and debug failure reporting.
- `print_match_debug_info` uses `MatchFinder::debug_where_text_equal` to make mismatches diagnosable.

## Control Flow
Tests parse rules or patterns, construct a single-file fixture, convert fixture file IDs into IDE file IDs, create `MatchFinder::in_context`, then either collect flattened matches or apply edit sets to the database file text. Parser tests assert exact parse error strings before any database setup.

## Dependencies
The file depends on `hir::attach_db`, `ide_db` fixture databases and local roots, `test_fixture::WithFixture`, `test_utils::RangeOrOffset`, `expect-test`, and the local `MatchFinder`/`SsrRule` implementation.

## Integration Points
It validates the public behavior expected by the IDE SSR entry points and lower-level matcher/replacer modules. The `single_file` helper is also a local test utility for SSR tests needing workspace-local roots and optional cursor selections.

## Risks
The tests assert many exact strings, including whitespace-normalized macro matches and parse diagnostics, so legitimate parser or formatter changes can require broad expect updates. Macro-expansion and semantic path cases are especially sensitive to HIR and hygiene changes outside this file.

## Test/Build Signals
Run this as part of the `ide-ssr` crate test suite, for example with the workspace test command targeting `ide-ssr`. Passing signals include all parser diagnostics matching exactly, no unexpected empty edit sets, and stable outputs for macro, UFCS, selection, and autoref/autoderef replacement cases.

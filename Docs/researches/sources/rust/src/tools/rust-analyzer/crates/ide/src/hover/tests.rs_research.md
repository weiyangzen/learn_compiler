# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/hover/tests.rs

## Purpose

This file is the main hover snapshot test corpus for rust-analyzer's `ide` crate. It validates that `Analysis::hover` returns the expected hover range, rendered markup, and hover actions for many Rust language constructs and rust-analyzer features. The tests exercise point hovers, range hovers, markdown/plain-text rendering, memory layout rendering, macro expansion behavior, documentation handling, type substitution, constant evaluation, goto-type actions, runnable actions, lint/feature hovers, keyword and primitive hovers, and regression cases.

The file is not production hover logic. Its purpose is to pin observable hover behavior through `expect_test` snapshots so changes in `hover` implementation, HIR display, semantic analysis, fixture parsing, or markup generation surface as test diffs.

## Important APIs and Data Structures

- `HOVER_BASE_CONFIG: HoverConfig<'_>` defines the default hover behavior used by most tests. It enables documentation, keyword hovers, markdown output, drop glue display, and a detailed `MemoryLayoutHoverConfig` with size, offset, alignment, padding, and niche reporting.
- `check`, `check_hover_no_result`, `check_hover_range`, `check_hover_range_no_results`, and related helpers are the primary test APIs. They build fixture analyses, call `analysis.hover`, format the observed result, and compare it with `Expect`.
- `check_hover_fields_limit`, `check_hover_enum_variants_limit`, and `check_assoc_count` override individual limits in `HoverConfig` to test truncation of struct fields, enum variants, union fields, and trait associated items.
- `check_hover_no_links`, `check_hover_no_memory_layout`, and `check_hover_no_markdown` validate configuration-sensitive rendering paths.
- `check_actions` and `check_hover_range_actions` compare `HoverAction` debug output. They normalize navigation ranges into minicore by replacing external ranges with empty sentinel ranges so snapshots are stable across internal fixture changes.
- `FileRange`, `TextRange`, and fixture helpers from `crate::fixture` represent the hover request position or selected range extracted from `#[rust_analyzer::rust_fixture]` input strings.
- `Expect` and `expect!` from `expect_test` are used for inline snapshot assertions.

## Control Flow

The common point-hover path is:

1. A test passes an annotated Rust fixture and an expected snapshot to a helper such as `check`.
2. `fixture::position` extracts an `Analysis` handle and cursor position from `$0` markers.
3. The helper calls `analysis.hover` with a `HoverConfig` and a zero-length `FileRange` at the cursor offset.
4. The returned `Hover` is unwrapped, and the hovered source text is sliced from `analysis.db.file_text(position.file_id)` using `hover.range`.
5. The helper formats `*{hovered_element}*` followed by `hover.info.markup`, then asserts equality with the inline expectation.

The range-hover path uses `fixture::range` or `fixture::range_or_position` instead of `fixture::position`. It sends a non-empty `FileRange` into `analysis.hover` and compares either markup or actions. No-result helpers assert that the hover result is `None`.

Action tests mutate only the returned `hover.info.actions` in memory before comparison. The mutation stubs navigation ranges for generated or minicore-backed targets outside the fixture file, avoiding unstable snapshots while preserving action kind, target names, module paths, and local navigation data.

## Dependencies

Direct imports are limited to test and IDE-facing infrastructure:

- `expect_test::{Expect, expect}` for snapshot tests.
- `ide_db::{FileRange, base_db::SourceDatabase, ra_fixture::RaFixtureConfig}` for file ranges, database file text access, and fixture configuration.
- `syntax::TextRange` and `span::TextSize` for hover ranges and range normalization.
- `hir::setup_tracing` for scoped tracing setup in `check`.
- `crate::{HoverConfig, HoverDocFormat, MemoryLayoutHoverConfig, MemoryLayoutHoverRenderKind, fixture}` for the hover API under test and fixture construction.

The fixtures themselves declare dependencies through rust-analyzer test directives such as `//- minicore: ...`, `//- proc_macros: ...`, edition markers, and multi-file fixture sections. Those directives are consumed by the fixture layer, not by this test file directly.

## Integration Points

- The file integrates with the public `Analysis::hover` IDE API through the same configuration object used by clients.
- It indirectly covers the hover implementation modules through end-to-end fixture calls rather than calling internal rendering functions.
- It depends on fixture parsing conventions: `$0` cursor/range markers, `//-` file directives, minicore declarations, proc-macro fixtures, and `#[rust_analyzer::rust_fixture]`.
- It validates integration with semantic layers because snapshots include inferred types, normalized paths, associated items, trait information, layout data, constant values, macro-expanded definitions, doc links, and runnable/test actions.
- It validates client-facing action payloads via `HoverAction::GoToType` and runnable-related hover actions.

## Risks

- Snapshot churn is high. Small changes in formatting, HIR display, memory layout calculation, path normalization, doc rendering, or fixture internals can affect many expectations.
- The helpers rely on `unwrap()` for `analysis.hover`, so infrastructure errors fail as panics rather than producing diagnostic context.
- The action range stubbing intentionally hides exact ranges for non-local generated targets. This makes snapshots stable but can miss regressions in those external focus/full ranges.
- `HOVER_BASE_CONFIG` enables many features at once. Tests using the default config may fail because of unrelated changes in memory layout, documentation, links, or drop-glue rendering unless the test uses a narrower helper.
- Because this is a very broad corpus, duplicated fixture patterns and long expected strings can make it hard to identify which behavior a failing snapshot is meant to protect.
- Some expected layout values depend on target/layout modeling in the test database and can change when compiler layout rules or rust-analyzer layout support evolves.

## Test/Build Signals

- The file itself is a test module: every `#[test]` function is intended to run under the crate's Rust test harness.
- Strong signals are inline `expect!` comparisons for hover markup and `expect.assert_debug_eq` for hover actions.
- Negative-path signals include `check_hover_no_result` and `check_hover_range_no_results`.
- Configuration-specific signals include no-markdown output, no-link output, no-memory-layout output, and field/variant/associated-item limit checks.
- Regression test names such as `regression_18238`, `issue_17871`, `issue_18613`, `regression_20190`, and `regression_20225` mark behaviors that previously broke or panicked.
- A practical targeted build signal would be running the rust-analyzer `ide` crate tests filtered to hover tests; this research pass did not execute the test suite.

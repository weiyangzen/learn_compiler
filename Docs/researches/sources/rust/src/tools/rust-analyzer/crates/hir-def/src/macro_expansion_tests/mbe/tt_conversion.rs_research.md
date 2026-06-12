# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mbe/tt_conversion.rs

## Purpose

`tt_conversion.rs` tests conversion between rust-analyzer syntax trees and explicit token trees used for declarative and procedural macro expansion. It verifies that token streams round-trip into the correct syntax node kind for each macro call site and that malformed token sequences produce stable parser recovery.

## Important APIs and Data Structures

- Uses `crate::macro_expansion_tests::check` with `expect_test::expect!`.
- Test cases cover compound tokens, literals, lifetimes, broken delimiter sequences, expression-site expansion failures, pattern-site failures, and float literal handling.
- The core data being validated is the bridge representation between syntax nodes, `tt` token trees, parsed macro expansion nodes, and rendered expansion text.

## Control Flow

Each test defines a small `macro_rules!` fixture and invokes it from a position that determines the expected expansion entry point: item, statement, expression, pattern, or type-like context. The shared `check` harness expands macro calls, parses the produced token tree through the appropriate parser entry point, renders parse errors when requested by `/*+errors*/`, and snapshots the rewritten source.

## Dependencies

Direct dependencies are `expect_test` and the shared `check` helper. Runtime behavior depends on `syntax_bridge`, `tt`, `mbe`, parser entry-point selection, literal tokenization, delimiter balancing, and macro expansion error reporting.

## Integration Points

This file sits at the boundary between syntax parsing and macro expansion. It is useful when changing token-tree conversion, float/lifetime lexing, parser recovery, or macro call-site classification because it exposes whether the expansion is interpreted as items, expressions, patterns, or statements.

## Risks

Small token spacing or tokenization changes can alter snapshots without changing the conceptual expansion. Broken delimiter and broken pattern tests are intentionally recovery-oriented, so a parser recovery improvement may require snapshot updates. Float literal tests guard against subtle lexing regressions around `0.`, exponent suffixes, and field-access-like token sequences.

## Test and Build Signals

Run the filtered `hir-def` tests for `macro_expansion_tests::mbe::tt_conversion`. Passing tests indicate that syntax-to-token-tree conversion preserves important token classes and that expansions parse through the expected call-site entry points without unexpected errors.

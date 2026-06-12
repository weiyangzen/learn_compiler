# Research: sources/rust/tests/ui/feature-gates/auxiliary/re_rebalance_coherence_lib.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `re_rebalance_coherence_lib`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: Postgres, AstPass, BatchInsert; traits: Backend, SupportsDefaultKeyword, QueryFragment; impls: SupportsDefaultKeyword for Postgres, Backend for Postgres, QueryFragment<DB> for BatchInsert<'a, T, Tab>

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/auxiliary/re_rebalance_coherence_lib.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present

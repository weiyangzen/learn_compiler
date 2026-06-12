# Research: sources/rust/tests/ui/internal/internal-unstable-noallow.rs

## Purpose

`sources/rust/tests/ui/internal/internal-unstable-noallow.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on rustc-internal unstable feature gating. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `internal-unstable-noallow.rs`.

## Important APIs and Data Structures

- External crate entries: `internal_unstable`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 4 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:internal_unstable.rs`.
- The source names external crates or built-in crates such as `internal_unstable`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/internal/internal-unstable-noallow.stderr`. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the rustc-internal unstable feature gating regression signal or invalidate expected diagnostics.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/internal/internal-unstable-noallow.rs`.
- Auxiliary build prerequisites: `aux-build:internal_unstable.rs`.
- Inline diagnostic density: 4 `ERROR` markers.

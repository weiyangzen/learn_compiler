# Research: sources/rust/tests/ui/inline-const/dont-eval-const-block-during-promotion.rs

## Purpose

`sources/rust/tests/ui/inline-const/dont-eval-const-block-during-promotion.rs` is a passing UI test in the Rust compiler UI suite focused on inline const expression semantics. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `dont-eval-const-block-during-promotion.rs`.

## Important APIs and Data Structures

- Import/re-export forms under test: `std::mem::offset_of`.
- Named types and traits: `Thing`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted.

## Dependencies

- It depends on standard library paths and prelude behavior.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/inline-const/dont-eval-const-block-during-promotion.fail.stderr`. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the inline const expression semantics regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/inline-const/dont-eval-const-block-during-promotion.rs`.
- Revision matrix: `revisions: pass fail`.

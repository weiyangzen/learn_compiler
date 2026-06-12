# Research: sources/rust/tests/ui/imports/underscore-imports/basic.rs

## Purpose

`sources/rust/tests/ui/imports/underscore-imports/basic.rs` is a passing UI test in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `basic.rs`.

## Important APIs and Data Structures

- External crate entries: `underscore_imports as _`, `core as _`.
- Import/re-export forms under test: `crate::m::Tr1 as _`, `crate::S as _`, `crate::m::Tr2 as _`, `super::*`, `self::middle::*`.
- Module declarations: `m`, `unused`, `outer`, `middle`, `inner`.
- Named types and traits: `S`, `Tr1`, `Tr2`.
- Impl blocks exercise receiver, trait, or coherence resolution for `Tr1 for crate::S`, `Tr2 for crate::S`.
- Functions and entry points include `tr1_is_in_scope`, `tr2_is_in_scope`, `check`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 2 `WARN` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:underscore-imports.rs`.
- The source names external crates or built-in crates such as `underscore_imports`, `core`.
- It depends on `core` path resolution and lang/prelude availability.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/imports/underscore-imports/basic.stderr`. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/underscore-imports/basic.rs`.
- Auxiliary build prerequisites: `aux-build:underscore-imports.rs`.
- Inline diagnostic density: 2 `WARN` markers.
- A successful run/check/build without stderr drift is the expected outcome.

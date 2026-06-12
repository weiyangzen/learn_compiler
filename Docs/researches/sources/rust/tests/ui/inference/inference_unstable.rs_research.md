# Research: sources/rust/tests/ui/inference/inference_unstable.rs

## Purpose

`sources/rust/tests/ui/inference/inference_unstable.rs` is a passing UI test in the Rust compiler UI suite focused on type inference and diagnostic recovery. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `inference_unstable.rs`.

## Important APIs and Data Structures

- External crate entries: `inference_unstable_iterator`, `inference_unstable_itertools`.
- Import/re-export forms under test: `inference_unstable_iterator::IpuIterator`, `inference_unstable_itertools::IpuItertools`.
- Functions and entry points include `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 10 `WARN` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:inference_unstable_iterator.rs`, `aux-build:inference_unstable_itertools.rs`.
- The source names external crates or built-in crates such as `inference_unstable_iterator`, `inference_unstable_itertools`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a passing UI test. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/inference/inference_unstable_featured.stderr`, `sources/rust/tests/ui/inference/inference_unstable.stderr`, `sources/rust/tests/ui/inference/inference_unstable_forced.stderr`. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the type inference and diagnostic recovery regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a passing UI test and compare any expected diagnostics/output for `sources/rust/tests/ui/inference/inference_unstable.rs`.
- Auxiliary build prerequisites: `aux-build:inference_unstable_iterator.rs`, `aux-build:inference_unstable_itertools.rs`.
- Inline diagnostic density: 10 `WARN` markers.
- A successful run/check/build without stderr drift is the expected outcome.

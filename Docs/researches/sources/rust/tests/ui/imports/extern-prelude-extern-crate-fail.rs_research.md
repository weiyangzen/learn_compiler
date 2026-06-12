# Research: sources/rust/tests/ui/imports/extern-prelude-extern-crate-fail.rs

## Purpose

`sources/rust/tests/ui/imports/extern-prelude-extern-crate-fail.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `extern-prelude-extern-crate-fail.rs`.

## Important APIs and Data Structures

- External crate entries: `two_macros`, `std as non_existent`.
- Module declarations: `n`, `m`.
- Functions and entry points include `check`, `main`.
- Local macro definitions include `define_std_as_non_existent`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Macro expansion is part of the tested path, so generated items/imports must be resolved with the intended hygiene and expansion ordering. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 2 `ERROR` markers, which the UI harness compares against expected stderr output.

## Dependencies

- Auxiliary crates declared by directives: `aux-build:two_macros.rs`.
- The source names external crates or built-in crates such as `two_macros`, `std`.
- It depends on standard library paths and prelude behavior.
- Compile flags affect the test: `compile-flags:--extern non_existent`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/imports/extern-prelude-extern-crate-fail.stderr`. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Macro hygiene and expansion timing can mask regressions if generated spans or names are simplified.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/extern-prelude-extern-crate-fail.rs`.
- Relevant compile flags: `compile-flags:--extern non_existent`.
- Auxiliary build prerequisites: `aux-build:two_macros.rs`.
- Inline diagnostic density: 2 `ERROR` markers.

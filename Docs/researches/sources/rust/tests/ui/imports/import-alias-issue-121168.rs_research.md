# Research: sources/rust/tests/ui/imports/import-alias-issue-121168.rs

## Purpose

`sources/rust/tests/ui/imports/import-alias-issue-121168.rs` is a compile-fail UI test with inline diagnostics in the Rust compiler UI suite focused on imports and name resolution. Its purpose is to lock down parser, resolver, type-checker, lint, or diagnostic behavior for the scenario named by `import-alias-issue-121168.rs`.

## Important APIs and Data Structures

- External crate entries: `import_alias_issue_121168_extern as nice_crate_name`.
- Functions and entry points include `use_foo_from_another_crate_without_importing_it_first`, `main`.

## Control Flow

Compilation starts from the crate root and, for run-pass tests, `main` executes the constructed expressions or assertions after name resolution and type checking succeed. Name resolution walks extern prelude entries, `extern crate` aliases, nested `use` trees, glob imports, and local module scopes before diagnostics or lint checks are emitted. The compile-fail path is anchored by 1 `ERROR` marker, which the UI harness compares against expected stderr output.

## Dependencies

- Auxiliary crates declared by directives: `aux-build: import-alias-issue-121168-extern.rs`.
- The source names external crates or built-in crates such as `import_alias_issue_121168_extern`.
- Compile flags affect the test: `compile-flags: --extern import_alias_issue_121168_extern`.

## Integration Points

The report target integrates with Rust’s `tests/ui` compiletest harness as a compile-fail UI test with inline diagnostics. Expected diagnostics are maintained in sibling stderr files such as `sources/rust/tests/ui/imports/import-alias-issue-121168.edition2021.stderr`, `sources/rust/tests/ui/imports/import-alias-issue-121168.edition2018.stderr`, `sources/rust/tests/ui/imports/import-alias-issue-121168.edition2015.stderr`. The crate builds against auxiliary test crates before the primary compile step. Compiler subsystems touched include parsing/attribute handling, macro expansion when present, name resolution, type checking, lints, and diagnostic rendering.

## Risks

- Behavior is intentionally narrow: small edits can change the imports and name resolution regression signal or invalidate expected diagnostics.
- Import ordering, glob ambiguity, extern-prelude shadowing, and privacy are sensitive to resolver implementation details.
- Diagnostic wording, span labels, and suggestions are part of the contract and may require stderr updates when compiler messages intentionally change.

## Test and Build Signals

- Primary signal: compiletest should classify this as a compile-fail UI test with inline diagnostics and compare any expected diagnostics/output for `sources/rust/tests/ui/imports/import-alias-issue-121168.rs`.
- Revision matrix: `revisions: edition2015 edition2018 edition2021`.
- Relevant compile flags: `compile-flags: --extern import_alias_issue_121168_extern`.
- Auxiliary build prerequisites: `aux-build: import-alias-issue-121168-extern.rs`.
- Inline diagnostic density: 1 `ERROR` marker.

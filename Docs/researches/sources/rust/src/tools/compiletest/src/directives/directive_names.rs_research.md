# Research: sources/rust/src/tools/compiletest/src/directives/directive_names.rs

## Purpose

`directive_names.rs` is the known directive registry used for early diagnostics. It is not a complete semantic handler table; it is a curated list that lets compiletest flag likely misspelled or trailing directives before running tests.

## Important APIs and Data Structures

- `KNOWN_DIRECTIVE_NAMES` is the main static list for Rust test directives.
- `KNOWN_DIRECTIVE_NAMES_SET` wraps that list in a lazily built `HashSet`.
- `KNOWN_HTMLDOCCK_DIRECTIVE_NAMES` and `KNOWN_JSONDOCCK_DIRECTIVE_NAMES` add rustdoc-specific check directives for those modes.

## Control Flow

`do_early_directives_check()` consults `KNOWN_DIRECTIVE_NAMES_SET` and, for rustdoc HTML/JSON modes, the mode-specific arrays. The list is also used to detect a second known directive token after a space on the same `//@` line.

## Dependencies

The file only depends on `HashSet` and `LazyLock`.

## Integration Points

`directives.rs` imports these sets for validation. `directives/tests.rs` verifies every handler name and externally handled ignore name appears in this registry.

## Risks

The list must stay synchronized with new handlers, externally handled directives, and target cfg names used in the Rust test suite. Missing entries produce false unknown-directive errors; stale entries can hide misspellings. Alphabetical tidy comments imply maintenance tooling may expect ordering.

## Test and Build Signals

The `handler_names` and `external_ignores` tests are direct consistency signals. Running compiletest collection on UI, rustdoc HTML, and rustdoc JSON suites exercises mode-specific names.

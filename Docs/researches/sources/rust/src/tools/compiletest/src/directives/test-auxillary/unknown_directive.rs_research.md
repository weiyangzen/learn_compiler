# Research: sources/rust/src/tools/compiletest/src/directives/test-auxillary/unknown_directive.rs

## Purpose

This fixture contains an intentionally unknown directive to verify early validation reports unregistered directive names.

## Important APIs and Data Structures

- The only content is `//@ needs-headpat`.
- It has no Rust APIs or data structures.

## Control Flow

`directives/tests.rs` includes this text and expects `do_early_directives_check()` to return an error, causing the local poisoned flag to be set.

## Dependencies

The fixture depends on `FileDirectives` extraction, `directive_names.rs` known-name lookup, and UI-mode early validation.

## Integration Points

It is used by `test_unknown_directive_check`.

## Risks

If a real `needs-headpat` directive were added, this fixture would stop testing the unknown path and would need a new bogus name.

## Test and Build Signals

The unit test should observe a validation error for this file.

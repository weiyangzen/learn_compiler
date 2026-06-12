# Research: sources/rust/src/tools/compiletest/src/directives/test-auxillary/known_directive.rs

## Purpose

This fixture supplies a known directive to confirm early validation accepts registered directive names.

## Important APIs and Data Structures

- The file contains `//@ ignore-wasm`.
- It has no Rust items or data structures.

## Control Flow

The directive test includes this file as text, parses directives, and runs `do_early_directives_check()` in UI mode. The known-name registry should accept `ignore-wasm`.

## Dependencies

The fixture depends on `directive_names.rs` containing `ignore-wasm` and on `line.rs` recognizing `//@`.

## Integration Points

It is used by `test_known_directive_check_no_error` in `directives/tests.rs`.

## Risks

Removing or renaming `ignore-wasm` in the known-name list would turn this fixture into a false failure even if semantic cfg handling still supports wasm conditions.

## Test and Build Signals

The expected signal is no poisoned directive check in the unit test.

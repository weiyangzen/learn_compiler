# Research: sources/rust/src/tools/compiletest/src/directives/test-auxillary/error_annotation.rs

## Purpose

This tiny fixture verifies that error annotation comments are not mistaken for compiletest directives during early directive validation.

## Important APIs and Data Structures

- The file contains `//@ check-pass` plus several `//~` error annotation forms.
- It has no Rust APIs beyond `fn main()`.

## Control Flow

`directives/tests.rs` loads this file with `include_str!()` and passes it through `FileDirectives::from_file_contents()` and `do_early_directives_check()`. Only `//@ check-pass` should be treated as a directive.

## Dependencies

The fixture depends on the parser behavior in `line.rs` and the early validation path in `directives.rs`.

## Integration Points

It supports `test_error_annotation_no_error`, protecting interaction between directive validation and UI expected-error annotations.

## Risks

If directive scanning broadened beyond `//@`, UI annotations such as `//~ ERROR` could become false unknown directives.

## Test and Build Signals

The signal is the unit test passing without setting the poisoned flag.

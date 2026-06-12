# Research: sources/rust/tests/ui/backtrace/auxiliary/line-tables-only-helper.rs

## Purpose

`sources/rust/tests/ui/backtrace/auxiliary/line-tables-only-helper.rs` is a compiler UI regression for panic backtrace emission, symbolization, subprocess behavior, and debug-info handling, centered on line tables only helper. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `baz`, `bar`, `foo`, `capture_backtrace`.
- attributes/features: `no_mangle`.

## Control flow

The file is organized as a direct compiletest fixture where type checking and diagnostics are the main flow. Representative calls or macros include `FnMut`, `cb`, `baz`, `bar`, `capture_backtrace`, `foo`, `std::backtrace::Backtrace::capture`, `unwrap`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

serves as an auxiliary crate/helper for sibling UI tests; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- sibling tests can import this file as an auxiliary crate.

## Risks

panic formatting and symbol names are target- and debug-info-sensitive

## Test/build signals

compiletest directives: `compile-flags: -Cstrip=none -Cdebuginfo=line-tables-only`.

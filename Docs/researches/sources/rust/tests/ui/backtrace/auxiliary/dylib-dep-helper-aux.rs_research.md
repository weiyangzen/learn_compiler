# Research: sources/rust/tests/ui/backtrace/auxiliary/dylib-dep-helper-aux.rs

## Purpose

`sources/rust/tests/ui/backtrace/auxiliary/dylib-dep-helper-aux.rs` is a compiler UI regression for panic backtrace emission, symbolization, subprocess behavior, and debug-info handling, centered on dylib dep helper aux. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `callback`, `callback_inlined`.
- constants/statics: `str`.
- attributes/features: `inline(never)`, `inline(always)`.

## Control flow

The file is organized as a direct compiletest fixture where type checking and diagnostics are the main flow. Representative calls or macros include `inline`, `FnOnce`, `f`, `file`, `line`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

serves as an auxiliary crate/helper for sibling UI tests.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- sibling tests can import this file as an auxiliary crate.

## Risks

panic formatting and symbol names are target- and debug-info-sensitive

## Test/build signals

compiletest directives: `compile-flags: -g -Cstrip=none -Cforce-frame-pointers=yes`.

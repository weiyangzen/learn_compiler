# Research: sources/rust/tests/ui/bootstrap/rustc_bootstrap.rs

## Purpose

`sources/rust/tests/ui/bootstrap/rustc_bootstrap.rs` is a compile-pass regression for bootstrap-only cfg, feature gate, and compiler-build behavior, centered on rustc bootstrap. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- attributes/features: `crate_type = "lib"`, `feature(rustc_attrs)`.

## Control flow

The file is organized as a direct compiletest fixture where type checking and diagnostics are the main flow. Representative calls or macros include `feature`. Successful compilation or the emitted diagnostics provide the result.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

platform and harness directives are part of the test contract

## Test/build signals

compiletest directives: `only-nightly`.

# Research: sources/rust/tests/ui/autoref-autoderef/autoderef-privacy.rs

## Purpose

`sources/rust/tests/ui/autoref-autoderef/autoderef-privacy.rs` is a run-pass regression for method receiver adjustment, auto-borrow, and deref candidate search, centered on autoderef privacy. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `f`, `deref`, `main`.
- structs: `Bar2`, `Baz2`, `Bar`, `Baz`.
- impls: `Bar2`, `Bar`.
- type aliases: `Target`.
- attributes/features: `allow(unused)`, `derive(Default)`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `allow`, `derive`, `Baz2`, `f`, `Baz`, `deref`, `assert`, `main`, `foo::Bar::default`, `foo::Baz::default`, and 1 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.

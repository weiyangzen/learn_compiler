# Research: sources/rust/tests/ui/borrowck/borrowck-autoref-3261.rs

## Purpose

`sources/rust/tests/ui/borrowck/borrowck-autoref-3261.rs` is a negative compiler UI case for borrow checker ownership, move, lifetime, mutability, and initialization rules, centered on borrowck autoref 3261. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `with`, `main`.
- structs: `X`.
- enums: `Either`.
- impls: `X`.

## Control flow

The test is organized around entry through `main`, panic path, match arm selection, or-pattern or closure flow. Representative calls or macros include `Left`, `Right`, `X`, `FnOnce`, `blk`, `main`, `Either::Right`, `with`, `Either::Left`, `panic`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift panic formatting and symbol names are target- and debug-info-sensitive borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR cannot borrow `x` as mutable more than once at a time.

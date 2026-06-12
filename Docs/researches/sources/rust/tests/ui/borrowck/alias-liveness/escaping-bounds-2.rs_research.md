# Research: sources/rust/tests/ui/borrowck/alias-liveness/escaping-bounds-2.rs

## Purpose

`sources/rust/tests/ui/borrowck/alias-liveness/escaping-bounds-2.rs` is a negative compiler UI case for borrow-check liveness for aliases, opaque types, and higher-ranked lifetimes, centered on escaping bounds 2. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `get_func`, `test`, `main`.
- traits: `Trait`.
- type aliases: `Gat`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `String::new`, `drop`, `main`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

only the Rust prelude and compiler UI harness.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift borrow-check changes can alter both acceptance and the primary diagnostic

## Test/build signals

inline expectations: ERROR temporary value dropped.

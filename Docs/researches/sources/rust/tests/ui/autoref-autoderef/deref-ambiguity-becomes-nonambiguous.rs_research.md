# Research: sources/rust/tests/ui/autoref-autoderef/deref-ambiguity-becomes-nonambiguous.rs

## Purpose

`sources/rust/tests/ui/autoref-autoderef/deref-ambiguity-becomes-nonambiguous.rs` is a negative compiler UI case for method receiver adjustment, auto-borrow, and deref candidate search, centered on deref ambiguity becomes nonambiguous. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `wrap`, `deref`, `main`, `below`.
- structs: `Value`.
- traits: `Wrap`.
- impls: `Wrap<fn`, `Wrap<F> for Value<Rc<dyn`, `Deref for Value<Rc<F>>`, `above`.
- type aliases: `Target`, `annotations`.

## Control flow

The test is organized around entry through `main`, auto-deref or overloaded deref adjustment. Representative calls or macros include `wrap`, `todo`, `Fn`, `deref`, `main`, `Value::wrap`, `clone`. The annotated failing expressions mark the expected compiler rejection points.

## Dependencies

imports `std::ops::Deref`, `std::rc::Rc`; standard library APIs.

## Integration points

- inline `//~` annotations connect specific source spans to expected diagnostics.

## Risks

diagnostic wording, span placement, or error ordering can make the UI expectation drift

## Test/build signals

inline expectations: ^ ERROR type annotations needed for `Value<Rc<_>>`.

# Research: sources/rust/tests/ui/dyn-compatibility/undispatchable-receiver-and-wc-references-Self.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `undispatchable-receiver-and-wc-references-Self.rs` (undispatchable receiver and wc references Self). It carries expected diagnostics such as `ERROR the trait `Fetcher` is not dyn compatible`.

## Important APIs/Data Structures
- Types/traits/unions: `Fetcher`.
- Functions/methods: `get`, `fetcher`, `foo`.
- Expected diagnostics: `ERROR the trait `Fetcher` is not dyn compatible`.

## Control Flow
- The flow is organized through helper functions such as `get`, `fetcher`, `foo`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `std::future::Future`, `std::pin::Pin`.
- compile flags from the source header: `compile-flags: --crate-type=lib`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Compiletest directives visible in the source: `compile-flags: --crate-type=lib`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 28 line(s), so review should focus on the local regression rather than broad project behavior.

# Research: sources/rust/tests/ui/methods/probe-error-on-infinite-deref.rs

## Purpose
- This test stresses method probing so candidate search reports the intended error without infinite recursion or unnecessary work.
- Source comments emphasize: Make sure that method probe error reporting doesn't get too tangled up on this infinite deref impl. See #130224.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `deref`, `main`.
- Structs: `Wrap`.
- Type aliases: `Target`.
- Impl blocks under test: `impl Deref for Wrap<T>`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- Imports include `std::ops::Deref`.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.

## Test/Build Signals
- The compile flags are `-Zwrite-long-types-to-disk=yes`, which are part of the behavior under test.
- Inline annotations expect diagnostics including `ERROR reached the recursion limit`, `ERROR no method named `lmao``.

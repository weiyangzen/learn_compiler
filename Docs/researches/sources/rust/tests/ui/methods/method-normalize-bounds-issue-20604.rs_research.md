# Research: sources/rust/tests/ui/methods/method-normalize-bounds-issue-20604.rs

## Purpose
- This UI test exercises Rust method lookup, receiver adjustment, and call resolution for a focused language edge case.
- Source comments emphasize: Test that we handle projection types which wind up important for resolving methods. This test was reduced from a larger example; the call to `foo()` at the end was failing to resolve because the

## Important APIs/Data Structures
- Functions: `finish`, `hash`, `hasher`, `foo`, `main`.
- Structs: `SipHasher`, `SipState`, `Map`.
- Traits: `Hasher`, `Hash`, `HashState`.
- Type aliases: `projection`, `Output`, `Wut`.
- Impl blocks under test: `impl Hasher for SipHasher`, `impl Hash<SipHasher> for isize`, `impl HashState for SipState`, `impl Map<S> where S: HashState, <S as HashState>::Wut: Hasher<Outpu...`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The central control path is method candidate probing: receiver adjustment, trait/inherent candidate collection, obligation evaluation, and final call or diagnostic selection.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with the UI test suite for type checking, method probe diagnostics, receiver adjustment, and trait-selection behavior.

## Risks
- Method lookup is order-sensitive; changes to autoderef/autoref, trait candidate filtering, or fallback inference can alter both accepted calls and diagnostic wording.
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.

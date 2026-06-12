# Research: sources/rust/tests/ui/privacy/auxiliary/private-inferred-type.rs

## Purpose
This auxiliary crate for privacy UI tests exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/auxiliary/private-inferred-type.rs`.

## Important APIs/Data Structures
- Local declarations: `function priv_fn`, `function method`, `function static_method`, `function priv_method`, `struct PrivTupleStruct`, `struct PubTupleStruct`, `struct Priv`, `struct Pub`, `enum PrivEnum`, `enum PubEnum`, `trait PrivTrait`, `trait PubTrait`, `impl PrivTrait`, `impl PubTrait`, `impl PubTupleStruct`, `impl Pub<Priv>`, `impl Pub<u8>`, `static PRIV_STATIC`, and 1 more.
- Crate attributes/features: `#![feature(decl_macro)]`.

## Control Flow
- The file is primarily declarative; compiletest drives rustc over the crate and checks item visibility, layout output, or diagnostics without a complex runtime path.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Cross-crate behavior is relevant: auxiliary crates either supply private/public items or are consumed by companion privacy tests.

## Integration Points
- Provides a cross-crate fixture consumed by privacy tests, so its public exports and hidden items form part of another test crate's environment.

## Risks
- Because this is a auxiliary crate for privacy UI tests, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- No explicit compiletest directive was found; default UI-test compilation and checked output are the primary signal.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/auxiliary/private-inferred-type.rs` (or the corresponding UI-test shard in the Rust test harness).

# Research: sources/rust/tests/ui/privacy/auxiliary/missing-mir-priv-bounds-extern-2.rs

## Purpose
This auxiliary crate for privacy UI tests exercises unreachable-pattern diagnostics, visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/auxiliary/missing-mir-priv-bounds-extern-2.rs`.

## Important APIs/Data Structures
- Local declarations: `function handle`, `function call_handler`, `function generic`, `struct Dummy`, `struct DummyToPriv`, `struct Priv`, `struct Unreachable`, `trait ToPriv`, `trait PubTr`, `trait PubTrHandler`, `trait GetUnreachable`, `impl Trait`, `impl PubTr`, `impl ToPriv`, `impl Unreachable`, `impl crate::GetUnreachable`, `type alias AssocPriv`, `type alias Assoc`, and 1 more.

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
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/auxiliary/missing-mir-priv-bounds-extern-2.rs` (or the corresponding UI-test shard in the Rust test harness).

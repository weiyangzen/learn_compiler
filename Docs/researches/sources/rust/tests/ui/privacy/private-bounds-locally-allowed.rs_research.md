# Research: sources/rust/tests/ui/privacy/private-bounds-locally-allowed.rs

## Purpose
This privacy and visibility UI test exercises visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/privacy/private-bounds-locally-allowed.rs`.

## Important APIs/Data Structures
- Local declarations: `trait Foo`, `trait FooImpl`.

## Control Flow
- The file is primarily declarative; compiletest drives rustc over the crate and checks item visibility, layout output, or diagnostics without a complex runtime path.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ check-pass; //@ compile-flags: --crate-type=lib.

## Integration Points
- Connects to name resolution, effective visibility computation, private-in-public checks, reexports, constructor privacy, and cross-crate metadata loading.

## Risks
- Because this is a privacy and visibility UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Visibility changes risk leaking private items across modules/crates or rejecting public APIs whose private components are intentionally allowed in context.

## Test/Build Signals
- Found 2 compiletest directive(s), including `//@ check-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/privacy/private-bounds-locally-allowed.rs` (or the corresponding UI-test shard in the Rust test harness).

# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-87455-static-lifetime-ice.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are lifetime and outlives constraints. It is tied to regression issue(s) #87455.

## Important APIs/Data Structures
- Important declarations include `trait Stream` at line 7; `type Item` at line 8; `fn poll_next` at line 9; `fn size_hint` at line 10; `trait TryStream` at line 15; `type Ok` at line 16; `type Error` at line 17; `fn try_poll_next` at line 19; `impl` at line 25; `type Ok` at line 29; `type Error` at line 30; `fn try_poll_next` at line 32; `trait ServerSentEvent` at line 40; `impl` at line 42; 7 additional item declarations.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission.

## Dependencies
imports `std::error::Error`, `std::pin::Pin`, `std::task::{Context, Poll}`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

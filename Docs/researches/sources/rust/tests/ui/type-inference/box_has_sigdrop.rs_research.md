# Research: sources/rust/tests/ui/type-inference/box_has_sigdrop.rs

## Purpose
This Rust UI test covers type inference and fallback behavior. The local stress points are closure typing, inference. It is tied to regression issue(s) #86868. Top-level comments frame the case as: `Inference, canonicalization, and significant drops should work nicely together.`; `Related issue: #86868`.

## Important APIs/Data Structures
- Important declarations include `fn main` at line 6.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
UI-test directives `@ known-bug: unknown`, `@ compile-flags: -Wrust-2021-incompatible-closure-captures`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ known-bug: unknown`; `@ compile-flags: -Wrust-2021-incompatible-closure-captures`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The expected outcome is inferred from compiletest defaults or from a companion test that depends on this auxiliary file.

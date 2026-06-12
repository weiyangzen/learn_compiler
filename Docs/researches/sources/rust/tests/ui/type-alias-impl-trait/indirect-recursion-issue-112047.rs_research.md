# Research: sources/rust/tests/ui/type-alias-impl-trait/indirect-recursion-issue-112047.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are async lowering, recursive types, associated types. It is tied to regression issue(s) #112047.

## Important APIs/Data Structures
- Important declarations include `trait Recur` at line 7; `type Recur` at line 8; `fn recur` at line 10; `fn recur` at line 13; `impl Recur` at line 17; `type Recur` at line 18; `fn recur` at line 20; `fn main` at line 26.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `core::future::Future`; feature gates `impl_trait_in_assoc_type`; UI-test directives `@ edition: 2021`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ edition: 2021`.
- Inline diagnostic signal: error=1.
- Representative annotations: error at line 22 (`recursion in an async block requires boxing`).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.

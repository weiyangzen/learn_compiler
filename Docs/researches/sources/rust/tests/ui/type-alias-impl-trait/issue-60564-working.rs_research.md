# Research: sources/rust/tests/ui/type-alias-impl-trait/issue-60564-working.rs

## Purpose
This Rust UI test covers type alias `impl Trait` (TAIT) behavior. The local stress points are closure typing, associated types. It is tied to regression issue(s) #60564.

## Important APIs/Data Structures
- Important declarations include `trait IterBits` at line 5; `type BitsIter` at line 6; `fn iter_bits` at line 7; `impl` at line 10; `type BitsIter` at line 18; `fn iter_bits` at line 19; `fn main` at line 24.
- Enabled unstable features include `impl_trait_in_assoc_type`, which are part of the tested compiler surface.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Closures appear in the flow, so closure parameter, capture, or return inference is part of the tested surface.

## Dependencies
feature gates `impl_trait_in_assoc_type`; UI-test directives `@ check-pass`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.

## Risks
- Expression-shape changes can alter expected-type propagation and therefore the inferred error path.

## Test/Build Signals
- Directives: `@ check-pass`.
- Inline diagnostic signal: no inline `//~` diagnostics in this source file.
- The file is expected to type-check without producing the annotated failure output.

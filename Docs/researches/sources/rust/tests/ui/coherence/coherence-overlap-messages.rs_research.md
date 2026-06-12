# Research: sources/rust/tests/ui/coherence/coherence-overlap-messages.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence overlap messages, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `bar`, `baz`, `quux`, `main`. Types/traits: `Foo`, `Bar`, `Baz`, `Quux`. Impl blocks cover `Foo for T`, `Foo for U`, `Bar for (T, u8)`, `Bar for (u8, T)`, `Baz<u8> for T`, `Baz<T> for u8`, `Quux<U, V> for T`, `Quux<U, U> for T`, plus 1 more. Compiler-facing constructs include `overlap detection`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 5 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 5 error(s), 0 warning(s), and 0 note/help marker(s).

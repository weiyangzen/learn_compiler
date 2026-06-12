# Research: sources/rust/tests/ui/closures/closure-bounds-cant-promote-superkind-in-struct.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets closure bounds cant promote superkind in struct, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `main`. Types/traits: `X`. Compiler-facing constructs include ``FnOnce` call semantics`, `auto trait propagation`, `closure return type checking`.

## Control Flow
The test enters through `main`; then expects 2 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates.

## Test/Build Signals
Inline annotations request 2 error(s), 0 warning(s), and 0 note/help marker(s).

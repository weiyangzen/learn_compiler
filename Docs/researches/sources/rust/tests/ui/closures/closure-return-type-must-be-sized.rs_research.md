# Research: sources/rust/tests/ui/closures/closure-return-type-must-be-sized.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets closure return type must be sized, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `a`, `foo`, `bar`, `baz`, `main`. Types/traits: `A`. Impl blocks cover `A for Box<dyn A>`. Compiler-facing constructs include ``FnOnce` call semantics`, ``FnMut` call semantics`, ``Fn` bounds`. Enabled unstable features: `unboxed_closures`.

## Control Flow
The test enters through `main`; then expects 9 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `crate::A`. Feature gates: `unboxed_closures`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior.

## Test/Build Signals
Inline annotations request 9 error(s), 0 warning(s), and 0 note/help marker(s).

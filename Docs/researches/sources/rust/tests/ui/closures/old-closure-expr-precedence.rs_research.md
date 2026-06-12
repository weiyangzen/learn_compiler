# Research: sources/rust/tests/ui/closures/old-closure-expr-precedence.rs

## Purpose
This source is a focused Rust UI regression for closure capture, call trait, inference, and diagnostic behavior. It targets old closure expr precedence, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include ordinary Rust expressions plus compiletest annotations.

## Control Flow
The test enters through `main`; then expects 0 error annotation(s) and 1 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for closure capture, call trait, inference, and diagnostic behavior. Compiletest directives steer the harness with `run-pass`. Closure integration points include HIR lowering, upvar capture analysis, borrow checking, trait selection for `Fn`/`FnMut`/`FnOnce`, and diagnostic suggestions.

## Risks
The main risk is that this reduced regression no longer reaches the intended compiler path after nearby language or diagnostic changes.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Inline annotations request 0 error(s), 1 warning(s), and 0 note/help marker(s).

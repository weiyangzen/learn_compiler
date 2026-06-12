# Research: sources/rust/tests/ui/definition-reachable/auxiliary/nested-fn-macro.rs

## Purpose
This auxiliary crate exposes a macro that calls a function through a nested private path. It tests whether nested macro-visible functions are considered reachable.

## Important APIs/Data Structures
Module `n` contains `pub(crate) mod p`, which defines `pub fn f() -> i32 { 12 }`. Public macro `m()` expands to `n::p::f()`.

## Control Flow
Calling `m!()` expands to a direct function call returning `12`.

## Dependencies
It uses `#![feature(decl_macro)]` only.

## Integration Points
The downstream UI test builds this as an auxiliary crate and invokes the macro across crate boundaries.

## Risks
Making the nested module fully public would remove the reachability edge case. Renaming paths requires updating the downstream test.

## Test/Build Signals
Expected signal is successful aux build and downstream run-pass assertion of `12`.

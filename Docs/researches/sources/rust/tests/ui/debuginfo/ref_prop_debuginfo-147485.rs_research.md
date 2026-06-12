# Research: sources/rust/tests/ui/debuginfo/ref_prop_debuginfo-147485.rs

## Purpose
This build-pass library regression test covers issue 147485 for reference propagation and debuginfo under optimization.

## Important APIs/Data Structures
`f(x: *const usize) -> &'static usize` creates references from a raw pointer twice. `g()` calls `f(&0)`.

## Control Flow
`f()` unsafely dereferences `x` into `a`, reassigns `a` from the same raw pointer, and returns it. `g()` supplies a pointer to a constant temporary for compilation coverage.

## Dependencies
It uses raw pointer dereference in `unsafe` blocks and compiler flags `-g -O`.

## Integration Points
The test exercises optimized reference propagation, local variable debug locations, and unsafe reference creation.

## Risks
The signature claims a `'static` reference from an arbitrary raw pointer; this file is for compiler build behavior, not safe API design. Runtime execution is not required.

## Test/Build Signals
Expected signal is successful optimized library compilation with debuginfo.

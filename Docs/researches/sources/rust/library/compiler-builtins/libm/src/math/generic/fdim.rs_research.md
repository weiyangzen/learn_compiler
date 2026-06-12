# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fdim.rs

## Purpose

Provides generic positive difference.

## Important APIs/Data Structures

`fdim<F>`

## Control Flow

returns zero when `x <= y`; otherwise returns the arithmetic subtraction `x - y`, letting NaNs propagate through the comparison/subtraction behavior

## Dependencies

Depends on `Float comparison and subtraction`.

## Integration Points

public `fdim*` wrappers

## Risks

overflow/inexact status is not explicitly tracked, and NaN semantics depend on ordinary float comparison

## Test/Build Signals

build coverage comes from wrapper compilation for all float widths; no local test module is present in this file

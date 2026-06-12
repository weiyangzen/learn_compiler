# Research: sources/rust/library/compiler-builtins/libm/src/math/fmin_fmax.rs

## Purpose

Defines public legacy IEEE 754 minNum/maxNum-style APIs.

## Important APIs/Data Structures

`fminf16/fminf/fmin/fminf128` and `fmaxf16/fmaxf/fmax/fmaxf128`.

## Control Flow

Each wrapper delegates directly to `generic::fmin` or `generic::fmax` for the enabled float width.

## Dependencies

Depends on generic min/max implementations and `Float` in tests.

## Integration Points

Public C/libm fmin/fmax family; distinct from 2019 minimum/maximum APIs.

## Risks

NaN selection, sNaN quieting expectations, and disregarded signed-zero ordering must remain distinct from newer APIs.

## Test/Build Signals

Extensive local tests cover zeros, infinities, NaNs, sNaNs, and ordering for all enabled widths.

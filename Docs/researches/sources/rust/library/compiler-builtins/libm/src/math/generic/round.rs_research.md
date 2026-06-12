# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/round.rs

## Purpose

Provides round half away from zero via truncation after a biased adjustment.

## Important APIs/Data Structures

`round<F>`

## Control Flow

constructs 0.5 and a tiny epsilon offset, copies the sign of the input to the offset, adds it, and truncates toward zero

## Dependencies

Depends on `generic `copysign`, `trunc_status`, and Float constants`.

## Integration Points

public round functions elsewhere in libm use this generic implementation

## Risks

ties and values near integer boundaries depend on the exact epsilon adjustment

## Test/Build Signals

build coverage comes through consumers; no local tests appear in this file

# Research: sources/rust-clippy/tests/ui/zero_ptr.rs

## Purpose
Tests replacing casts from integer zero to raw pointers with null pointer APIs, including inferred pointer casts and MSRV-gated const contexts.

## Important APIs/Data Structures
Primary lint: `clippy::zero_ptr`. Uses raw pointer casts, helper `foo`, local integer variable control, and `#[clippy::msrv]`.

## Control Flow
Direct `0 as *const/_` and function arguments trigger; casting a variable containing zero is currently a control. Const context behavior depends on MSRV.

## Dependencies
Depends on raw pointer syntax and Clippy MSRV logic.

## Integration Points
Checks lint behavior in expressions, function arguments, type ascription, and const functions.

## Risks
Suggestions must respect MSRV and type inference for `*const` versus `*mut`.

## Test/Build Signals
UI comments mark expected `zero_ptr` diagnostics.

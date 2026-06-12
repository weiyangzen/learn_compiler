# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/maddness-is-avoidable.rs

## Purpose

This expectation validates C++ nested helper naming for a reduced `RefPtr`/`Proxy` case. It ensures bindgen avoids pathological name generation while preserving both C-compatible structs.

## Important APIs and Data Structures

Structs include `RefPtr`, `RefPtr_Proxy`. Representation attributes observed: `C`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

The main risk is accidental emission drift: adding or removing even an empty binding changes what this regression expects.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/new-type-alias.rs

## Purpose

This expectation validates newtype alias generation for constants and transparent wrappers. It checks that alias constants are expressed through typed wrapper values rather than raw primitives.

## Important APIs and Data Structures

Structs include `Foo`, `Bar`, `Baz`, `Bang`. Type aliases include `Boom`. Constants include `true_`, `Foo_A`, `Bar_A`, `Baz_A`, `Bang_A`, `Boom_A`. Representation attributes observed: `transparent`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

The main risk is accidental emission drift: adding or removing even an empty binding changes what this regression expects.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness.

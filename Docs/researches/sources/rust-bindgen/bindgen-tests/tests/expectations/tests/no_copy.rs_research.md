# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/no_copy.rs

## Purpose

This expectation validates a source annotation that suppresses `Copy`/`Clone` for an otherwise copiable struct. It leaves `Debug` and `Default` derives intact.

## Important APIs and Data Structures

Structs include `CopiableButWait`. Representation attributes observed: `C`. Derive sets include `Debug, Default`.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

The main risk is accidental emission drift: adding or removing even an empty binding changes what this regression expects.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Trait-derive presence or absence is itself a test signal for bindgen option handling.

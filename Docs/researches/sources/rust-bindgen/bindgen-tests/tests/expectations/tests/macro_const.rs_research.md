# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/macro_const.rs

## Purpose

This expectation validates macro constants of several literal kinds: integers, chars, floats, arithmetic expressions, long constants, and byte strings containing invalid UTF-8.

## Important APIs and Data Structures

Constants include `foo`, `CHAR`, `CHARR`, `FLOAT`, `FLOAT_EXPR`, `LONG`, `INVALID_UTF8`. No representation attributes are emitted. No derive sets are emitted.  

## Control Flow

The file is declarative: constants, type aliases, structs, modules, and layout assertion blocks are evaluated at compile time rather than driving runtime behavior.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot.

## Risks

The main risk is accidental emission drift: adding or removing even an empty binding changes what this regression expects.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Constant values and literal types are the core regression signal for macro parsing.

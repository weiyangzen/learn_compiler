# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-447.rs

## Purpose
validates nested namespace type paths in generated constructor wrappers.

## Important APIs/Data Structures
`GuardObjectNotifier`, `JSAutoCompartment`, extern constructor, and unsafe `new` wrapper.

## Control Flow
constructor flow mirrors C++ placement construction into `MaybeUninit` then returns the initialized value.

## Dependencies
depends on nested Rust modules and a mangled external constructor symbol.

## Integration Points
integrates `mozilla::detail` arguments with root-level C++ class constructor generation.

## Risks
risk is namespace path regression or incorrect ownership/initialization around the unsafe constructor.

## Test/Build Signals
layout assertions for placeholders and successful wrapper compilation are the signals.

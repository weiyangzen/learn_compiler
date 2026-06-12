# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2556.rs

## Purpose
records a nested namespace static with a C++ mangled `link_name`.

## Important APIs/Data Structures
module `root`, struct `nsSize`, nested module `foo`, and extern static `kFallbackIntrinsicSize`.

## Control Flow
Rust access to the static flows through `root::foo::kFallbackIntrinsicSize`; no functions are executed.

## Dependencies
depends on `std::os::raw::c_int` and an external linked static symbol.

## Integration Points
integrates C++ namespace-local/static data into the generated Rust module hierarchy.

## Risks
risks include mangled-name drift, namespace path mismatch, and incorrect struct layout for the extern static.

## Test/Build Signals
layout assertions check `nsSize` size 8, alignment 4, and field offsets before the extern static type-checks.

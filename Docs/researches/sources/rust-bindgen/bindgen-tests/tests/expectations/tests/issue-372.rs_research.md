# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-372.rs

## Purpose
checks namespace and method wrapper generation for a JS value API taking an enum.

## Important APIs/Data Structures
module `root::JS`, struct `Value`, enum `JSWhyMagic`, extern `Value_a`, and inherent wrapper `Value::a`.

## Control Flow
calling `Value::a` forwards to the unsafe extern function with `self` and the enum argument.

## Dependencies
depends on an external C++ symbol named with `#[link_name]` and Rust raw pointer ABI.

## Integration Points
integrates C++ member functions in nested namespaces into Rust inherent methods.

## Risks
risks include empty-enum fallback representation, extern symbol drift, and unsafe wrapper misuse.

## Test/Build Signals
layout checks for `Value` and compilation of the extern wrapper provide the test signal.

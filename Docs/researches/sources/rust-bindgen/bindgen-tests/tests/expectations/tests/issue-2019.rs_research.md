# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/issue-2019.rs

## Purpose
checks generated inherent methods for opaque-ish C++ value types with linked constructors or methods.

## Important APIs/Data Structures
structs `A` and `B`, layout assertions, extern symbols, and inherent wrappers in `impl A`/`impl B`.

## Control Flow
method calls enter unsafe extern `C` functions via thin inherent wrappers, passing `self` as a mutable pointer.

## Dependencies
depends on `std::mem`, `std::os::raw`, and linked C++ symbols expressed with `#[link_name]`.

## Integration Points
integrates Rust callers with bindgen's C++ method wrapper generation and symbol naming expectations.

## Risks
risks include incorrect `this` pointer mutability, symbol-name mismatch, and opaque layout size changes.

## Test/Build Signals
compile-time layout assertions plus successful Rust type checking of extern wrappers are the test signals.

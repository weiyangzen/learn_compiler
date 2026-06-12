# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/attribute_warn_unused_result_no_attribute_detection.rs

## Purpose
This snapshot verifies the same warn-unused-result source shape when attribute detection is disabled. The generated APIs should omit Rust `#[must_use]`.

## Important APIs/data structures
`Foo` is an addressable one-byte struct. The extern method `Foo_foo` and free function `foo` return `c_int`, but neither is annotated with `#[must_use]`. The inherent unsafe wrapper `Foo::foo` forwards to `Foo_foo`.

## Control flow
The only runtime flow is the wrapper method's direct FFI call.

## Dependencies
The binding uses `std::os::raw::c_int`, unsafe extern blocks, `link_name`, and layout checks.

## Integration points
It is a golden output for the bindgen option that disables attribute detection.

## Risks
This test intentionally distinguishes diagnostics from ABI. Accidentally adding `#[must_use]` would be a behavior change even though generated symbols and layout are unchanged.

## Test/build signals
Layout assertions enforce `Foo` size/alignment 1. Snapshot comparison validates absence of `#[must_use]`.

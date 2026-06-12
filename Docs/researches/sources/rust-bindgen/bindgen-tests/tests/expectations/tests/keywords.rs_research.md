# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/keywords.rs

## Purpose

This expectation validates bindgen name sanitization for C identifiers that collide with Rust primitive names, strict keywords, reserved words, and contextual keywords. The generated bindings preserve the original symbol names with `link_name` while exposing Rust-safe identifiers with trailing underscores.

## Important APIs and Data Structures

Extern statics include `u8_`, `u16_`, `u32_`, `u64_`, `i8_`, `i16_`, `i32_`, `i64_`, `f32_`, `f64_`, `usize_`, `isize_`, `bool_`, `str_`, and 42 more. No representation attributes are emitted. No derive sets are emitted.  

## Control Flow

Runtime control flow crosses the FFI boundary through 56 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Mangled or keyword-colliding symbols depend on `#[link_name]` to bind Rust-safe identifiers to original linker names. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations.

## Risks

Changing symbol names, mangling, or keyword escaping can compile while breaking linker resolution.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version.

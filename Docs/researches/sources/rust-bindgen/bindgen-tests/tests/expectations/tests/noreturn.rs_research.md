# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/noreturn.rs

## Purpose

This expectation validates lowering of no-return C functions. It records how bindgen maps different declarations into extern functions returning never type or regular types.

## Important APIs and Data Structures

Extern functions include `f`, `g`, `h`, `i`, `j`. No representation attributes are emitted. No derive sets are emitted.  

## Control Flow

Runtime control flow crosses the FFI boundary through 7 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Mangled or keyword-colliding symbols depend on `#[link_name]` to bind Rust-safe identifiers to original linker names. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations.

## Risks

Changing symbol names, mangling, or keyword escaping can compile while breaking linker resolution. Callback fields are nullable; callers must handle `None` before invoking function pointers.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version.

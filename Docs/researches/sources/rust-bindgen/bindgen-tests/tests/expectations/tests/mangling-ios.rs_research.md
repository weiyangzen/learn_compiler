# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/mangling-ios.rs

## Purpose

This target-specific expectation validates the iOS C++ symbol name selected for `foo`. It records the platform ABI spelling through an unsafe extern declaration.

## Important APIs and Data Structures

Extern functions include `foo`. No representation attributes are emitted. No derive sets are emitted.  

## Control Flow

Runtime control flow crosses the FFI boundary through 1 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations.

## Risks

The main risk is accidental emission drift: adding or removing even an empty binding changes what this regression expects.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version. Target-specific mangling differences are intentional and should be validated on the matching platform configuration.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/mangling-win32.rs

## Purpose

This target-specific expectation validates Windows 32-bit C++ and calling-convention mangling. It includes `fastcall` and `stdcall` functions in addition to the common class/static-member surface.

## Important APIs and Data Structures

Structs include `Foo`. Extern statics include `Foo_sBar`. Extern functions include `foo`, `fast_call_func_no_args`, `fast_call_func_many_args`, `std_call_func_no_args`, `std_call_func_many_args`. Representation attributes observed: `C`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

Runtime control flow crosses the FFI boundary through 2 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Mangled or keyword-colliding symbols depend on `#[link_name]` to bind Rust-safe identifiers to original linker names. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 1 size, 1 alignment, and 0 offset assertion expression(s). Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations.

## Risks

Changing symbol names, mangling, or keyword escaping can compile while breaking linker resolution. Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version. Target-specific mangling differences are intentional and should be validated on the matching platform configuration.

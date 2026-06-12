# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/merge_extern_blocks_post_1_82.rs

## Purpose

This expectation validates extern block merging for Rust versions where unsafe extern blocks are required or formatted differently after Rust 1.82. It checks namespace-local structs and functions are grouped correctly.

## Important APIs and Data Structures

Extern functions include `foo`, `bar`. Modules include `root`. Representation attributes observed: `C`. Derive sets include `Debug, Default, Copy, Clone`.  

## Control Flow

Runtime control flow crosses the FFI boundary through 2 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`. Mangled or keyword-colliding symbols depend on `#[link_name]` to bind Rust-safe identifiers to original linker names. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 2 size, 2 alignment, and 2 offset assertion expression(s). Generated Rust modules model C++ namespaces or allowlisted module scopes. Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations.

## Risks

Changing symbol names, mangling, or keyword escaping can compile while breaking linker resolution. Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version.

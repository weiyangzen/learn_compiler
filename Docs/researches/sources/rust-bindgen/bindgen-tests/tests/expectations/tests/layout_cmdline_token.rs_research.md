# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_cmdline_token.rs

## Purpose

This expectation validates callback-heavy command-line token structures. It checks that token headers, parse operation tables, numeric token data, and their function-pointer typedefs are emitted with stable layout.

## Important APIs and Data Structures

Structs include `cmdline_token_hdr`, `cmdline_token_ops`, `cmdline_token_num_data`, `cmdline_token_num`. Enums include `cmdline_numtype`. Type aliases include `cmdline_parse_token_hdr_t`, `cmdline_parse_token_num_t`. Representation attributes observed: `C`, `u32`. Derive sets include `Debug, Copy, Clone`, `Debug, Default, Copy, Clone`, `Debug, Copy, Clone, Hash, PartialEq, Eq`.  There are 3 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime control flow crosses the FFI boundary through 4 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 4 size, 4 alignment, and 9 offset assertion expression(s). Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations. Function-pointer typedefs integrate C callback tables with nullable Rust `Option<unsafe extern "C" fn(...)>` values.

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots. Callback fields are nullable; callers must handle `None` before invoking function pointers.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version.

# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_array_too_long.rs

## Purpose

This expectation validates generation for large fixed arrays in IP fragmentation data structures. It captures how bindgen emits nested arrays and aligned packet containers when array lengths exceed common small cases.

## Important APIs and Data Structures

Structs include `ip_frag`, `ip_frag_key`, `ip_frag_pkt`, `ip_frag_pkt__bindgen_ty_1`, `rte_mbuf`. Enums include `_bindgen_ty_1`. Constants include `RTE_CACHE_LINE_SIZE`, `RTE_LIBRTE_IP_FRAG_MAX_FRAG`, `IP_LAST_FRAG_IDX`, `IP_FIRST_FRAG_IDX`, `IP_MIN_FRAG_NUM`, `IP_MAX_FRAG_NUM`. Representation attributes observed: `u32`, `C`, `align(64)`. Derive sets include `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Debug, Default, Copy, Clone, Hash, PartialEq, Eq`.  There are 3 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Control flow is limited to generated constructors and default implementations. These zero-initialize C-compatible records and otherwise leave behavior to consumers that fill fields before FFI use.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 4 size, 4 alignment, and 15 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

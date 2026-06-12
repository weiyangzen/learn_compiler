# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_mbuf.rs

## Purpose

This expectation validates the DPDK `rte_mbuf` binding, including cache-line alignment, nested unions, bitfield accessors, marker aliases, and atomic/reference-count helper structs. It is a dense ABI regression file for packet-buffer layout.

## Important APIs and Data Structures

Structs include `__BindgenBitfieldUnit`, `rte_atomic16_t`, `rte_mbuf`, `rte_mbuf__bindgen_ty_2__bindgen_ty_1`, `rte_mbuf__bindgen_ty_3__bindgen_ty_1`, `rte_mbuf__bindgen_ty_3__bindgen_ty_1__bindgen_ty_1__bindgen_ty_1`, `rte_mbuf__bindgen_ty_3__bindgen_ty_2`, `rte_mbuf__bindgen_ty_5__bindgen_ty_1`, `rte_mempool`. Unions include `rte_mbuf__bindgen_ty_1`, `rte_mbuf__bindgen_ty_2`, `rte_mbuf__bindgen_ty_3`, `rte_mbuf__bindgen_ty_3__bindgen_ty_1__bindgen_ty_1`, `rte_mbuf__bindgen_ty_4`, `rte_mbuf__bindgen_ty_5`. Type aliases include `phys_addr_t`, `MARKER`, `MARKER8`, `MARKER64`. Constants include `RTE_CACHE_LINE_MIN_SIZE`, `RTE_CACHE_LINE_SIZE`. Generated bitfield/helper methods include `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, `set_const`, `raw_set_const`, `l2_type`, `set_l2_type`, and 51 more. Generated inherent or trait methods include `new`, `get_const`, `raw_get_const`. Representation attributes observed: `C`, `align(64)`. Derive sets include `Copy, Clone, Debug, Default, Eq, Hash, Ord, PartialEq, PartialOrd`, `Debug, Default, Copy, Clone, Hash, PartialEq, Eq`, `Copy, Clone`. The generated `__BindgenBitfieldUnit` API provides endian-aware `get_bit`, `set_bit`, `get`, `set`, raw pointer accessors, and const setters for C bitfields. There are 8 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime behavior is local to generated helper methods and compile-time layout checks; no `extern "C"` block is emitted in this snapshot. Unsafe helper methods operate on raw pointers or packed storage but do not call foreign code.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 19 size, 13 alignment, and 38 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Bitfield helpers are sensitive to endian handling, raw pointer offsets, and packed-field widths. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

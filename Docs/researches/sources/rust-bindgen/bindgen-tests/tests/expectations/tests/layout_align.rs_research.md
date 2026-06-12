# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_align.rs

## Purpose

This expectation validates layout generation for aligned DPDK-style structs, incomplete arrays, and packed bitfield accessors. It focuses on preserving C alignment, field offsets, and endian-aware bit extraction for network-facing data structures.

## Important APIs and Data Structures

Structs include `__BindgenBitfieldUnit`, `__IncompleteArrayField`, `rte_kni_fifo`, `rte_eth_link`. Generated bitfield/helper methods include `get_bit`, `raw_get_bit`, `set_bit`, `raw_set_bit`, `get`, `raw_get`, `set`, `raw_set`, `set_const`, `raw_set_const`, `as_ptr`, `as_mut_ptr`, and 15 more. Generated inherent or trait methods include `new`, `get_const`, `raw_get_const`. Representation attributes observed: `C`. Derive sets include `Copy, Clone, Debug, Default, Eq, Hash, Ord, PartialEq, PartialOrd`, `Default`, `Debug`, `Debug, Default, Copy, Clone`. The generated `__BindgenBitfieldUnit` API provides endian-aware `get_bit`, `set_bit`, `get`, `set`, raw pointer accessors, and const setters for C bitfields. There are 1 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime behavior is local to generated helper methods and compile-time layout checks; no `extern "C"` block is emitted in this snapshot. Unsafe helper methods operate on raw pointers or packed storage but do not call foreign code.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 8 size, 2 alignment, and 6 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Bitfield helpers are sensitive to endian handling, raw pointer offsets, and packed-field widths. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

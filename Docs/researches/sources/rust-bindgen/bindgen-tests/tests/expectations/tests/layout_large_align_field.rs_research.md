# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_large_align_field.rs

## Purpose

This expectation validates IP fragmentation table structures with large-alignment fields, incomplete array helpers, and cache-line-aligned packet queues. It targets cases where a member alignment affects enclosing struct size and offsets.

## Important APIs and Data Structures

Structs include `__BindgenOpaqueArray8`, `__IncompleteArrayField`, `ip_frag`, `ip_frag_key`, `ip_frag_pkt`, `ip_frag_pkt__bindgen_ty_1`, `ip_pkt_list`, `ip_frag_tbl_stat`, `rte_ip_frag_tbl`, `rte_mbuf`. Enums include `_bindgen_ty_1`. Constants include `RTE_CACHE_LINE_SIZE`, `RTE_LIBRTE_IP_FRAG_MAX_FRAG`, `IP_LAST_FRAG_IDX`, `IP_FIRST_FRAG_IDX`, `IP_MIN_FRAG_NUM`, `IP_MAX_FRAG_NUM`. Extern functions include `as_ptr`, `as_mut_ptr`, `as_slice`, `as_mut_slice`. Generated inherent or trait methods include `new`. Representation attributes observed: `C, align(8)`, `C`, `u32`, `align(64)`. Derive sets include `PartialEq, Eq, Copy, Clone, Debug, Hash`, `Default`, `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Debug, Copy, Clone`, `Debug, Default, Copy, Clone`, `Debug`.  There are 6 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime behavior is local to generated helper methods and compile-time layout checks; no `extern "C"` block is emitted in this snapshot. Unsafe helper methods operate on raw pointers or packed storage but do not call foreign code.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 7 size, 7 alignment, and 34 offset assertion expression(s).

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target.

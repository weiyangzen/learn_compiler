# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/layout_array.rs

## Purpose

This expectation validates arrays embedded in DPDK allocator and mempool structures, including aligned opaque arrays and function-pointer operation tables. It confirms bindgen can model fixed-size C arrays and callback typedefs in layout-sensitive structs.

## Important APIs and Data Structures

Structs include `__BindgenOpaqueArray8`, `rte_mempool`, `rte_mempool_ops`, `rte_spinlock_t`, `rte_mempool_ops_table`, `malloc_heap`, `malloc_heap__bindgen_ty_1`, `malloc_elem`. Type aliases include `rte_mempool_alloc_t`, `rte_mempool_free_t`, `rte_mempool_enqueue_t`, `rte_mempool_dequeue_t`, `rte_mempool_get_count`. Constants include `RTE_CACHE_LINE_SIZE`, `RTE_MEMPOOL_OPS_NAMESIZE`, `RTE_MEMPOOL_MAX_OPS_IDX`, `RTE_HEAP_NUM_FREELISTS`. Representation attributes observed: `C, align(8)`, `C`, `align(64)`. Derive sets include `PartialEq, Eq, Copy, Clone, Debug, Hash`, `Debug`, `Debug, Copy, Clone, Hash, PartialEq, Eq`, `Debug, Default, Copy, Clone, Hash, PartialEq, Eq`.  There are 4 explicit `Default` implementations, generally using zeroed `MaybeUninit` for C-compatible initialization.

## Control Flow

Runtime control flow crosses the FFI boundary through 5 `extern "C"` block(s). Rust code does not implement the foreign behavior; it declares symbols, optional function pointers, or message-send wrappers and relies on the linker/runtime to supply implementations.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. C scalar and void types are taken from `std::os::raw`. Zero-initializing defaults depend on `std::mem::MaybeUninit` and `ptr::write_bytes`. Compile-time ABI checks depend on `std::mem::offset_of!`, `size_of`, and `align_of`. External symbols require matching C/C++ objects or libraries at link/load time.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. ABI integration is checked by 5 size, 5 alignment, and 15 offset assertion expression(s). Extern declarations are integration points to C/C++ linker symbols rather than Rust implementations. Function-pointer typedefs integrate C callback tables with nullable Rust `Option<unsafe extern "C" fn(...)>` values.

## Risks

Any upstream C layout, target ABI, or Rust representation change can trip the compile-time layout assertions. Zeroed defaults may be invalid for some semantic C++ objects even when they are useful for ABI snapshots. Callback fields are nullable; callers must handle `None` before invoking function pointers.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness. The const assertion block must type-check, proving expected size, alignment, and field offsets for the configured target. Extern block syntax and link-name attributes must compile for the target Rust edition and compiler version.

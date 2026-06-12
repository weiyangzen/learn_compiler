# Research: sources/rust/src/tools/miri/src/shims/unix/linux/mem.rs

## Purpose
`mem.rs` implements Linux `mremap` support for Miri. It models only the subset that corresponds to valid realloc-like resizing of an mmap allocation.

## Important APIs and Data Structures
`EvalContextExt::mremap` is the sole public extension method. It reads `old_address`, `old_size`, `new_size`, and `flags`, validates Linux `mremap` constraints, and calls Miri's allocator reallocation path for `MiriMemoryKind::Mmap`.

## Control Flow
The shim first reads the guest pointer and sizes. It returns `MAP_FAILED` with `EINVAL` if the old address is not page-aligned or the new size is zero.

It rejects `MREMAP_FIXED` and `MREMAP_DONTUNMAP` as unsupported. It also requires `MREMAP_MAYMOVE`; without that flag it returns `MAP_FAILED` and `EINVAL`.

For the supported case, it uses page alignment and calls `reallocate_ptr` with the old mmap size, new mmap size, mmap memory kind, and zero initialization for any newly added bytes. The new pointer is returned to the guest.

## Dependencies
The file depends on Miri allocation helpers, page size/alignment from machine state, libc constants `MREMAP_FIXED`, `MREMAP_DONTUNMAP`, `MREMAP_MAYMOVE`, and `MAP_FAILED`, and `rustc_abi::Size`.

## Integration Points
`linux/foreign_items.rs` dispatches the `mremap` symbol here. The generic Unix memory mapping shim creates and removes `MiriMemoryKind::Mmap` allocations, so this file must preserve those allocation invariants.

## Risks
The implementation intentionally omits fixed-address remapping and `DONTUNMAP`. It treats supported `mremap` as allocator reallocation, which is much narrower than Linux kernel behavior. Correctness depends on allocations having page alignment and the old size matching the existing mmap allocation.

## Test and Build Signals
Signals include Linux Miri tests for mmap resizing, invalid alignment, zero new size, unsupported flags, and `MAP_FAILED` errno behavior. Build failures would mostly come from missing Linux libc constants or allocator API changes.

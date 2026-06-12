# Research: sources/rust/library/std/src/sys/alloc/zkvm.rs

## Purpose
Implements the zkVM `System` allocator as a bump-like aligned allocation interface with no deallocation.

## Important APIs/Data Structures
Implements `GlobalAlloc for System` with `alloc` calling `abi::sys_alloc_aligned` and `dealloc` intentionally doing nothing.

## Control Flow
Allocation forwards size and alignment to the zkVM ABI. Deallocation ignores the pointer and layout, documenting that this allocator never frees memory.

## Dependencies
Depends on `crate::sys::pal::abi`, `GlobalAlloc`, `Layout`, and `System`.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "zkvm"`. It pairs with zkVM args/env shims that also query the platform ABI.

## Risks
Memory is never reclaimed, so long-running or allocation-heavy programs can exhaust available memory. Callers must not assume deallocation has an effect.

## Test/Build Signals
Build signal is zkVM target cfg. Runtime validation should check alignment, allocation failure behavior, and acceptable leak semantics for the platform.

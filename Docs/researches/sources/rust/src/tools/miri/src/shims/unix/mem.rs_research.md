# Research: sources/rust/src/tools/miri/src/shims/unix/mem.rs

## Purpose

This file implements a deliberately restricted `mmap`/`munmap` model for Unix targets. It supports allocator-like anonymous private mappings and full deallocation, not general virtual memory management or file-backed mappings.

## Important APIs and Data Structures

- `EvalContextExt::mmap` reads target arguments, validates flags/protections/length/fd/offset, rounds allocation length to a page multiple, and allocates zero-initialized `MiriMemoryKind::Mmap` memory.
- `EvalContextExt::munmap` validates page alignment, rounds length to a page multiple, and deallocates the exact mapped allocation with `MemoryKind::Machine(MiriMemoryKind::Mmap)`.
- Key libc constants are `MAP_PRIVATE`, `MAP_ANONYMOUS`, `MAP_SHARED`, `MAP_FIXED`, `PROT_READ`, `PROT_WRITE`, and `MAP_FAILED`.

## Control Flow

`mmap` first reads all operands and handles a macOS/Solarish std guard-page hack: when called from std with `MAP_FIXED`, it returns the requested address without creating a mapping. For normal paths it requires exactly one of private/shared, nonzero length, `fd == -1`, no `MAP_FIXED`, `PROT_READ | PROT_WRITE`, exactly `MAP_PRIVATE | MAP_ANONYMOUS`, and zero offset. It rounds up to the machine page size, rejects overflow or target-usize overflow with `EINVAL`/`MAP_FAILED`, then allocates zeroed memory at page alignment and returns the pointer.

`munmap` reads the pointer and length, rejects non-page-aligned addresses and invalid rounded lengths, then calls `deallocate_ptr` with the exact size and page alignment. Partial unmapping is rejected by the underlying allocation-kind and size checks as undefined behavior rather than modeled as virtual-memory splitting.

## Dependencies

The implementation depends on Miri memory allocation/deallocation, machine page size/alignment, target libc constants, target pointer-size limits, last-error handling, and target OS detection for the std guard-page workaround.

## Integration Points

The Unix foreign item layer delegates `mmap` and `munmap` calls here. Rust allocators and libraries that request anonymous memory can run through this shim. The allocated memory kind helps Miri distinguish mmap-backed allocations during deallocation and diagnostics.

## Risks

This is not a full POSIX `mmap`: file mappings, shared mappings, fixed mappings, execute/no-access protections, nonzero offsets, and partial unmaps are unsupported. The macOS/Solarish std guard-page shortcut returns a provenance-less requested address and is intentionally special-cased. Length rounding and target-usize overflow handling must stay consistent with page-size assumptions. Valid native programs using mmap for anything beyond malloc-like anonymous memory will need `cfg(miri)` or will fail under Miri.

## Test and Build Signals

Build signals are normal Unix Miri compilation. Runtime signals include allocator tests that use anonymous private mmap, zero-initialized mapped memory, correct `EINVAL`/`MAP_FAILED` for invalid zero or overflowing lengths, UB/diagnostics for partial or wrong-kind unmaps, and std startup on macOS/Solarish without unsupported guard-page failures.

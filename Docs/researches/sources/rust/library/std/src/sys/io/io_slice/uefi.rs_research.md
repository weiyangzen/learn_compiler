# Research: sources/rust/library/std/src/sys/io/io_slice/uefi.rs

## Purpose
This file implements UEFI-specific vectored buffer descriptors for networking APIs.

## Important APIs/Data Structures
It defines `#[repr(C)]` `IoSlice<'a>` and `IoSliceMut<'a>` with a `u32` length, data pointer, and lifetime `PhantomData`.

## Control Flow
Constructors convert slice lengths to `u32` with `try_into().unwrap()`. `advance` checks that the requested amount fits and does not exceed the remaining length, updates length, and advances the pointer. Accessors reconstruct immutable or mutable Rust slices.

## Dependencies
It uses `PhantomData` and `slice`. The file notes that UEFI file vectored writes are unsupported as of UEFI 2.11, so this primarily serves UEFI networking APIs.

## Integration Points
Selected by `sys/io/mod.rs` for `target_os = "uefi"` and consumed by UEFI networking/file abstractions through the standard `IoSlice` names.

## Risks
Buffers larger than `u32::MAX` panic at construction. Raw pointer accessors require the stored pointer and lifetime to remain valid. The ABI layout must match UEFI networking expectations.

## Test/Build Signals
UEFI target builds and networking vectored I/O tests are the main signals. No file-local tests exist.

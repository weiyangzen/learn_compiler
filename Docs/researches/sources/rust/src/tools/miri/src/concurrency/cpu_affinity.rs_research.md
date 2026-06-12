# Research: sources/rust/src/tools/miri/src/concurrency/cpu_affinity.rs

## Purpose
This file implements Miri's representation of thread CPU affinity masks. It mirrors libc-style `cpu_set_t` layout enough for affinity shims while limiting support to `MAX_CPUS`.

## Important APIs/data structures
`MAX_CPUS` is 1024, matching common `CPU_SETSIZE`. `CpuAffinityMask` wraps a fixed `[u8; MAX_CPUS / 8]`. `new` creates the default mask for available CPUs, `chunk_size` returns the target `c_ulong` size, `as_slice` exposes raw bytes, and `from_array` masks user-provided bytes against available CPUs and rejects empty masks.

## Control flow
`new` starts with all zero bytes and sets every CPU below `cpu_count`. `set` ignores out-of-range CPUs, computes the containing target `c_ulong` chunk, respects target endian, and sets the appropriate bit in either a 32-bit or 64-bit chunk. `from_array` ANDs the incoming bytes with the default available-CPU mask and returns `None` if no CPU remains selected.

## Dependencies
The module depends on Rust target layout through `LayoutOf`, `helpers::path_ty_layout` for `core::ffi::c_ulong`, and `rustc_abi::Endian`. It uses `crate::*` for helper traits and bug reporting.

## Integration points
Threading or libc shims for `sched_getaffinity`, `sched_setaffinity`, and related APIs can use this mask to serialize and validate affinity data according to the interpreted target rather than the host.

## Risks
Only 32-bit and 64-bit target `c_ulong` chunks are supported; other sizes trigger `bug!`. CPUs above 1023 are silently ignored, matching the fixed-size mask but not all host APIs. Endianness and pointer-width handling are subtle because the byte representation must match the target, not the host.

## Test/build signals
Useful tests should cover little- and big-endian layouts, 32- and 64-bit `c_ulong`, empty-mask rejection, masking to available CPU count, and out-of-range CPU handling. Build failures would surface unsupported target layouts.

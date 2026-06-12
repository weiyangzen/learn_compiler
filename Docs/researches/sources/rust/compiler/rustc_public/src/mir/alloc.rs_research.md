# Research: sources/rust/compiler/rustc_public/src/mir/alloc.rs

## Purpose
This module represents global allocations and allocation IDs in stable MIR, and provides target-endian helpers for reading allocation bytes as integers.

## Important APIs/data structures
`GlobalAlloc` covers function pointers, vtables, lazy statics, memory allocations, and type ID segments. `AllocId` is the stable provenance/allocation handle. `GlobalAlloc::vtable_allocation` queries the allocation ID for a vtable when possible. `read_target_uint` and `read_target_int` decode byte slices into 128-bit integer buffers according to target endianness.

## Control flow
`From<AllocId> for GlobalAlloc` delegates to the compiler interface. `vtable_allocation` delegates by reference to the compiler interface. Integer readers zero-fill a 16-byte buffer on the correct side based on `MachineInfo::target_endianness`, then call the matching endian conversion.

## Dependencies
The module depends on monomorphized instances/statics, target `Endian` and `MachineInfo`, type allocation and trait-ref types, stable index helpers, `Error`, `ThreadLocalIndex`, and `with`.

## Integration points
Constant evaluation, static initializer evaluation, vtable handling, and allocation/provenance consumers use this module. The integer helpers support interpreting allocation bytes in a target-correct way.

## Risks
The helpers assume byte slices fit within 128 bits; longer slices will fail through `read_exact` slicing behavior or panic-prone indexing if misused. VTable allocation only applies to `GlobalAlloc::VTable`, returning `None` for other variants.

## Test/build signals
Tests should cover little- and big-endian integer decoding, all `GlobalAlloc` variants through bridge conversion, vtable lookup success/failure, and serialization of `AllocId`.

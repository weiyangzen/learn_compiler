# Research: sources/rust/library/coretests/tests/intrinsics.rs

## Purpose
This file tests selected core and std intrinsics in runtime and const contexts. It covers `TypeId`, const `assume`, `write_bytes`, branch hints, const allocation/deallocation runtime behavior, three-way comparison, carrying multiply-add fallbacks, and vtable lookup by type id.

## Important APIs/Data Structures
Important APIs include `core::any::TypeId`, `core::intrinsics::{assume, write_bytes, likely, unlikely, three_way_compare, const_allocate, const_deallocate}`, `core::intrinsics::fallback::CarryingMulAdd`, `std::intrinsics::type_id_vtable`, and `std::ptr::DynMetadata`.

## Control Flow
Tests are mostly direct assertions. Const-context tests define constants or const blocks and assert evaluated values. Carrying-multiply tests call a generic fallback helper for signed and unsigned 32-bit and 128-bit cases. Vtable tests query whether a concrete type implements a debug trait object target.

## Dependencies
The file depends on unstable intrinsic features, const evaluation support, debug trait metadata, and unsafe blocks for low-level intrinsic calls.

## Integration Points
It is included as the `intrinsics` module in the coretests crate and protects compiler intrinsic lowering plus library fallback code.

## Risks
Risks include const/runtime semantic drift, incorrect byte fill values, signed carry handling, metadata unsoundness, or unsafe intrinsic contracts being accidentally weakened.

## Test/Build Signals
Passing tests signal that these intrinsic entry points compile, evaluate, and return expected values in both const and runtime contexts.

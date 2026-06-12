# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/pointer.rs

## Purpose

`pointer.rs` defines target pointer arithmetic helpers, provenance abstraction, CTFE provenance packing, and the generic `Pointer` type used by interpreter values and allocations. It keeps pointer offsets deliberately private so callers do not confuse relative allocation offsets with absolute addresses.

## Important APIs and Data Structures

- `PointerArithmetic` extends `HasDataLayout` with pointer-size, target `usize`/`isize`, truncation, and sign-extension helpers.
- `Provenance` abstracts pointer provenance semantics through `OFFSET_IS_ADDR`, `WILDCARD`, formatting, and allocation-ID recovery.
- `CtfeProvenance` packs an `AllocId`, immutable flag, and shared-reference flag into a `NonZero<u64>`.
- `Pointer<Prov = CtfeProvenance>` stores a provenance value plus an offset `Size`.
- `Pointer<Option<Prov>>` represents either a provenanced pointer or a bare address/no-provenance pointer.

## Control Flow

Pointer construction starts from an `AllocId`, `CtfeProvenance`, `Pointer::new`, or `Pointer::without_provenance` for bare addresses. CTFE provenance is derived from an `AllocId`, then optionally marked as shared or immutable by setting high-bit flags. Formatting delegates to the provenance implementation, so CTFE and `AllocId` provenance print as allocation-relative pointers while bare `None` provenance prints as an address or null pointer.

Pointer arithmetic uses `wrapping_offset` and `wrapping_signed_offset`; both wrap and truncate through the target data layout. `Pointer<Option<Prov>>::into_pointer_or_addr` splits maybe-provenance pointers into either a full pointer or an absolute address, while `Pointer<CtfeProvenance>::prov_and_relative_offset` exposes the safe CTFE relative-offset pair.

## Dependencies

The file depends on `rustc_abi::{HasDataLayout, Size}`, `rustc_data_structures::static_assert_size`, rustc encode/hash derives, and `AllocId` from the parent interpret module. It does not access `TyCtxt` directly; target-specific behavior is supplied through `HasDataLayout`.

## Integration Points

`value.rs` embeds `Pointer<Prov>` inside `Scalar::Ptr` and converts scalars to and from maybe-provenance pointers. `error.rs` uses pointer formatting in UB and unsupported-operation diagnostics. `mod.rs` re-exports `CtfeProvenance`, `Pointer`, `PointerArithmetic`, and `Provenance` for the rest of MIR interpretation and allocation code.

## Risks

The meaning of `Pointer.offset` depends on provenance. Bypassing the higher-level APIs can cause relative offsets to be treated as physical addresses or vice versa. `CtfeProvenance` reserves the top two bits for flags, so `AllocId`s with those bits set are invalid in CTFE provenance. `OFFSET_IS_ADDR` controls whether pointer-to-integer casts are allowed; an incorrect implementation can either reject valid operations or permit invalid provenance erasure.

## Test and Build Signals

Signals include passing CTFE/Miri pointer arithmetic tests, diagnostics that print allocation-relative pointers clearly, and 64-bit size assertions for `Pointer` and `Pointer<Option<CtfeProvenance>>`. Cross-target tests should confirm pointer-size truncation/sign-extension behavior on 32-bit and 64-bit data layouts.

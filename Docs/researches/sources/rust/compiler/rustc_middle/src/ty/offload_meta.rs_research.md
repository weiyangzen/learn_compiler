# Research: sources/rust/compiler/rustc_middle/src/ty/offload_meta.rs

## Purpose

`offload_meta.rs` computes metadata for values passed to offloaded target kernels. It records payload size information and mapping flags that mirror Clang/OpenMP offload mapping semantics.

## Important APIs and Data Structures

- `OffloadMetadata` stores `payload_size` and mapping `mode`.
- `OffloadSize` is either `Static(u64)` or `Slice { element_size: u64 }`.
- `MappingFlags` is a `u64` bitflag set with OpenMP-style flags such as `TO`, `FROM`, `PTR_AND_OBJ`, `TARGET_PARAM`, `LITERAL`, `IMPLICIT`, `PRESENT`, `NON_CONTIG`, and `MEMBER_OF`.
- `OffloadMetadata::from_ty` derives metadata directly from a type.
- `OffloadMetadata::handle_abi` expands scalar-pair ABI arguments into per-field metadata.
- `get_payload_size` recursively computes static and slice element sizes.
- `MappingFlags::from_ty` classifies type kinds into offload mapping modes.

## Control Flow

`from_ty` calls `get_payload_size` and `MappingFlags::from_ty`. Size computation unwraps references and raw pointers recursively, treats slices as dynamic payloads with a statically known element size, and otherwise queries the fully monomorphized layout size. `handle_abi` inspects the argument ABI backend representation; scalar pairs are split into two layout fields and each field gets separate metadata, while all other representations produce one metadata entry for the original type.

Mapping flag selection is type-kind based. Scalar primitive values become literal implicit mappings. ADTs, tuples, arrays, aliases, params, shared refs, and const raw pointers are mapped `TO`. Mutable pointers/refs, slices, strings, dynamics, foreign, pattern, and unsafe-binder types are mapped `TO | FROM`. Callable, coroutine, inference, bound, placeholder, never, and error types emit a diagnostic and return empty flags.

## Dependencies

The file depends on `bitflags`, `rustc_abi::BackendRepr`, `TyAbiInterface`, `ArgAbi`, `TyCtxt`, `Ty`, `TypingEnv`, `PseudoCanonicalInput`, layout queries, and Rust mutability classification.

## Integration Points

This metadata is intended for OpenMP-style offload lowering and target kernel argument handling. It integrates with ABI layout through `ArgAbi` and `TyAbiInterface::field`, and with target-independent type layout through `tcx.layout_of` in a fully monomorphized typing environment.

## Risks

The file contains a FIXME noting that payload-size logic is not yet solid. It uses `unwrap()` on layout queries, so unsupported or too-generic types can ICE rather than gracefully diagnose. Mapping decisions are coarse and may over-copy or under-copy complex aggregate, pointer, and DST cases. Scalar-pair splitting depends on ABI field projection matching the backend representation.

## Test and Build Signals

Signals include offload tests for primitive literals, structs, tuples, arrays, immutable and mutable references, raw pointers, slices, strings, and scalar-pair ABI arguments. Negative tests should cover unsupported callable/coroutine/inference-like types and verify diagnostics. Layout-dependent tests should exercise slice element size and static aggregate size computation.

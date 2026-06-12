# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lasx/types.rs

## Purpose

This file defines the LoongArch LASX 256-bit SIMD vector types exported by `core_arch`. It supplies the public Rust equivalents of C LASX register types, plus internal lane-specific `repr(simd)` helper structs used when lowering intrinsic calls to precise vector element layouts.

## Important APIs and Data Structures

- `m256i`: public 256-bit integer vector wrapper declared through the shared `types!` macro as `4 x i64`. The documentation explicitly treats it as a bit container that may be interpreted as signed or unsigned lanes of 8, 16, 32, or 64 bits.
- `m256`: public 256-bit floating vector with eight `f32` lanes.
- `m256d`: public 256-bit floating vector with four `f64` lanes.
- Internal SIMD helper structs: `__v32i8`, `__v16i16`, `__v8i32`, `__v4i64`, unsigned counterparts, `__v8f32`, and `__v4f64`. These are `pub(crate)` `#[repr(simd)]` wrappers over fixed-size arrays.
- Transitional public aliases: `v32i8`, `v16i16`, `v8i32`, `v4i64`, `v32u8`, `v16u16`, `v8u32`, `v4u64`, `v8f32`, and `v4f64`. All are unstable and map back to one of the three canonical public vector types.

## Control Flow

There is no runtime control flow. The `types!` macro expands type definitions and related trait/representation support used throughout `stdarch`. The rest of the file is static type declarations and aliases.

## Dependencies

- Depends on the surrounding `core_arch` type-definition macro infrastructure through `types!`.
- Relies on unstable Rust SIMD representation support via `#[repr(simd)]`.
- Uses the unstable feature gate `stdarch_loongarch` with issue `117427` for all public LASX vector types and aliases.

## Integration Points

- LASX intrinsic modules import these canonical public types and internal `__v*` shapes to transmute between Rust-facing register wrappers and LLVM intrinsic ABI vector types.
- The C compatibility mapping is intentional: `m256i`, `m256`, and `m256d` correspond to `__m256i`, `__m256`, and `__m256d` from `lasxintrin.h`.
- The temporary `v*` aliases preserve compatibility for existing callers while moving the public API toward the canonical `m256*` names.

## Risks

- ABI and alignment are central: documentation states in-memory layout matches equivalent arrays but alignment differs and function-call ABI may not match. Any change to vector shape or alignment could break intrinsic calls or external compatibility.
- `m256i` is intentionally polymorphic at the bit level, so callers and intrinsic wrappers must choose the correct signedness and lane width before transmuting.
- The transitional aliases are public unstable API. Removing or changing them requires coordination with the stabilization/deprecation path for `stdarch_loongarch`.
- Internal `repr(simd)` helper structs must remain consistent with LLVM intrinsic signatures. A lane-count mismatch would likely compile but produce wrong lowering or invalid ABI behavior.

## Test and Build Signals

- This file should be validated by building `core_arch` for a LoongArch64 target with LASX enabled, because `repr(simd)` and ABI lowering are target-sensitive.
- Intrinsic compile tests should exercise all public `m256*` types and representative aliases to catch visibility, feature-gate, and transmute-shape regressions.
- Runtime tests, where LoongArch LASX hardware or emulation is available, should verify load/store and arithmetic intrinsics using the types because layout errors may not be obvious from type checking alone.

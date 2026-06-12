# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/mod.rs

## Purpose

This file is the AArch64 NEON/ASIMD public module for `core_arch`. It exposes the generated NEON intrinsic surface, defines the AArch64-specific `f64` vector types that are not supplied by the shared generated table, and provides hand-written implementations for selected scalar-width or `f64`/`p64` intrinsics. The module is stable under `neon_intrinsics` since Rust 1.59.0.

The file also owns a large test module that checks selected hand-written intrinsics and broad generated load/store families. It ends by wiring in shared ARM NEON test modules for table lookup, shift-and-insert, load, and store behavior.

## Important APIs and Data Structures

- `mod generated;` plus `pub use self::generated::*` forms the main public NEON API surface. Most intrinsics and many vector aggregate types come from generated code, while this file supplements gaps and AArch64-specific cases.
- `float64x1_t` and `float64x2_t` are defined with the local `types!` macro as one-lane and two-lane `f64` SIMD vector wrappers.
- `float64x1x2_t`, `float64x1x3_t`, `float64x1x4_t`, `float64x2x2_t`, `float64x2x3_t`, and `float64x2x4_t` are `#[repr(C)]`, `Copy`, `Clone`, and `Debug` tuple structs used by multi-register load/store intrinsics.
- `shift_right_and_insert!` is a crate-visible helper macro for "shift right and insert" intrinsics. It converts operands to `Simd<$ty, $width>`, preserves the high bits from the first operand, shifts the second operand right by an immediate count, combines both pieces, and special-cases a full-width shift by returning the first operand.
- Hand-written public functions include `vld1_dup_f64`, `vld1q_dup_f64`, `vld1_lane_f64`, `vld1q_lane_f64`, `vbsl_f64`, `vbsl_p64`, `vbslq_f64`, `vbslq_p64`, `vadd_f64`, `vaddq_f64`, `vadd_s64`, `vadd_u64`, `vaddd_s64`, `vaddd_u64`, `vext_p64`, `vext_f64`, `vdup*_f64`, `vdup*_p64`, `vmov*_f64`, `vmov*_p64`, `vget_lane_f64`, `vshld_n_*`, `vshrd_n_*`, and `vsrad_n_*`.

## Control Flow

The module is mostly a flat collection of inline intrinsic wrappers. Runtime branching is minimal:

- Load lane wrappers dereference the pointer and insert into the selected SIMD lane after compile-time immediate validation.
- `vld1q_dup_f64` loads lane zero through `vld1q_lane_f64::<0>` and duplicates it with `simd_shuffle!`.
- Bitwise select functions compute `(mask & b) | (!mask & c)` through SIMD bit operations and `transmute` where float or polynomial vector interpretation differs from integer bits.
- Scalar add functions use either `simd_add` for vector operands or `wrapping_add` for scalar `i64`/`u64`.
- Single-lane extract functions such as `vext_p64`, `vext_f64`, and `vget_lane_f64` assert the only valid immediate value and return/extract that lane.
- Immediate shift functions enforce NEON immediate ranges at compile time. Signed right shift maps `N == 64` to a 63-bit arithmetic shift, while unsigned right shift returns zero for `N == 64`.
- `vsrad_n_*` calls the corresponding shift-right helper and wraps the addition.

## Dependencies

- Imports from `crate::core_arch::arm_shared::*` provide shared ARM vector aliases, polynomial types, macros, and generated support used by both ARM and AArch64 NEON modules.
- Imports from `crate::core_arch::simd::*` and `crate::intrinsics::simd::*` provide SIMD vector constructors and low-level operations such as `simd_add`, `simd_and`, `simd_or`, `simd_xor`, `simd_shr`, `simd_extract!`, `simd_insert!`, and `simd_shuffle!`.
- `crate::intrinsics::*` supplies compile-time assertion macros such as `static_assert!` and `static_assert_uimm_bits!`.
- `crate::mem::transmute` is used for bit-preserving conversions between typed vector wrappers.
- Tests depend on `stdarch_test::{assert_instr, simd_test}` and target-feature-gated execution.

## Integration Points

- Public users import these APIs through `core::arch::aarch64` or `std::arch::aarch64`; this file is a major part of that architecture module.
- The generated module is the primary integration boundary for bulk NEON coverage. Changes here can shadow, supplement, or rely on generated intrinsic names and types.
- `shift_right_and_insert!` is exported with `pub(crate) use` so related generated/shared NEON code can reuse the same implementation pattern.
- `#[target_feature(enable = "neon")]` on public wrappers ties each function to AArch64 NEON code generation and to the `simd_test(enable = "neon")` test harness.
- `#[rustc_legacy_const_generics]` preserves the historical argument order for immediate operands in stable intrinsics.
- The bottom-of-file test module imports shared test files from `../../arm_shared/neon`, so behavior here must stay compatible with shared ARM NEON assumptions.

## Risks

- Many functions are stable public ABI/API surface. Renaming, changing const-generic validation, or altering tuple struct layout would be a breaking change.
- Unsafe pointer loads and stores rely on callers providing valid addresses for the required element count and alignment expectations of the lowered instruction.
- `transmute`-based bit reinterpretation is central to polynomial and floating-point operations; mismatched vector widths or lane counts would silently corrupt semantics.
- Immediate validation is compile-time only. Incorrect bounds in `static_assert!` checks can either reject valid ACLE forms or permit invalid codegen.
- `shift_right_and_insert!` handles full-width shifts specially to avoid invalid SIMD shifts; changing that branch risks undefined or target-dependent behavior.
- The module still contains naming comments such as replacing "neon" with "asimd", indicating some terminology or architecture naming debt.
- Generated and hand-written APIs must not drift apart. A generated intrinsic with the same name or different type signature would create conflicts.

## Test and Build Signals

- Most public wrappers carry `#[cfg_attr(test, assert_instr(...))]` annotations that assert the expected AArch64 instruction mnemonic, including `ldr`, `ld1r`, `ld1`, `bsl`, `fadd`, `add`, `dup`, `fmov`, and expected `nop` lowering for some scalar/single-lane forms.
- The local `tests` module uses `#[simd_test(enable = "neon")]` to validate arithmetic, shifts, bitwise select, load, store, duplication, lane insert/extract, and generated wide load/store round trips.
- Additional generated load/store round-trip tests are grouped by target features: `neon`, `neon,fp16`, and `neon,aes`; some fp16 tests are ignored under Miri or excluded for `arm64ec`.
- Shared test modules are included for table lookup, shift-and-insert, load, and store behavior.
- I did not run tests for this research pass. Meaningful execution requires the Rust stdarch test harness and an AArch64-capable target or emulator with the relevant target features.

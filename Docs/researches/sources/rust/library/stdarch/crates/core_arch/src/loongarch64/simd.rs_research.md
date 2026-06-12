# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/simd.rs

## Purpose

This file provides internal SIMD helper functions and macro templates used to implement LoongArch64 LSX/LASX intrinsic wrappers. It normalizes common vector operations across lane types and generates public target-feature-gated wrappers that transmute between public LoongArch vector register types and concrete `core_arch::simd` lane vectors.

## Important APIs/Data Structures

- `SimdExt`: a crate-internal const trait with associated type `Elem` and unsafe `splat(v: i64) -> Self`.
- `impl_simd_ext!`: implements `SimdExt` for signed and unsigned integer vectors from 128-bit and 256-bit families: 8-, 16-, 32-, and 64-bit lanes.
- Helper operations:
  - Arithmetic/absolute: `simd_abs`, `simd_absd`, `simd_adda`, `simd_madd`, `simd_msub`.
  - Bitwise: `simd_andn`, `simd_bitclr`, `simd_bitrev`, `simd_bitset`, `simd_nor`, `simd_not`, `simd_orn`.
  - Floating fused forms: `simd_fmsub`, `simd_fnmadd`, `simd_fnmsub`.
  - Shift helpers: `simd_shl`, `simd_shr`, with per-lane shift masks.
  - `simd_splat`, delegating to `SimdExt::splat`.
- Wrapper-generating macros:
  - `impl_vv`: one vector input to vector output.
  - `impl_gv`: scalar/general input to vector output.
  - `impl_sv`: signed immediate to vector output.
  - `impl_vvv`: two vector inputs to vector output.
  - `impl_vuv`: vector plus unsigned immediate.
  - `impl_vug`: vector plus unsigned immediate to scalar/general output.
  - `impl_vsv`: vector plus signed immediate.
  - `impl_vvvv`: three vector inputs to vector output.
  - `impl_vugv`: vector plus unsigned immediate plus scalar/general input to vector output.

## Control Flow

Helper functions are straight-line SIMD expressions built from `crate::intrinsics::simd` operations. For example, `simd_abs` compares against a zero splat, negates negative lanes, and selects per lane; `simd_shl` and `simd_shr` mask shift counts based on lane bit width before shifting.

The macros generate public wrappers with a consistent flow:

1. Apply `#[target_feature(enable = $ft)]`, unstable attributes, and inline hints.
2. Validate const immediates when the generated API has one.
3. Transmute public output/input register types into concrete SIMD lane vectors.
4. Call the supplied operation path.
5. Transmute the concrete SIMD result back to the public output type or cast scalar lane results to the requested scalar type.

## Dependencies

- Uses `crate::intrinsics::simd` as `is` for portable SIMD intrinsics such as comparisons, arithmetic, bitwise operations, shuffles, negation, and FMA.
- Uses `crate::core_arch::simd` vector types through macro-generated `SimdExt` impls.
- Uses `transmute` and `size_of`, expected to be available from surrounding module prelude/imports.
- Uses `static_assert_uimm_bits!` and `static_assert_simm_bits!` from `macros.rs`.
- The generated public functions share the `stdarch_loongarch` unstable feature gate.

## Integration Points

- This is an implementation support module for `loongarch64::lsx` and `loongarch64::lasx`; its macros are exported only as `pub(super)`.
- It complements `loongarch64/lsx/types.rs` by converting between public register wrappers and concrete lane vectors.
- The helper operations let generated LSX/LASX wrappers express instructions that are simple compositions of generic SIMD primitives.
- Target feature strings supplied to macros determine whether wrappers require `lsx`, `lasx`, or another LoongArch feature.

## Risks

- Heavy use of `unsafe` and `transmute` means type size and lane layout must remain exactly compatible.
- Shift masking changes raw shift counts to architecture-style lane-limited counts; incorrect element type metadata would silently produce wrong masks.
- Const trait use is gated by `stdarch_const_helpers`, so compiler feature support is part of the contract.
- Macro-generated APIs can hide mistakes in argument order, immediate signedness, target feature strings, or scalar cast widths.
- Floating fused helpers depend on the semantics of `simd_fma` and negation matching the target intrinsic specification.

## Test/Build Signals

- Compile tests should instantiate every macro family across representative lane types so transmute sizes, feature gates, and immediate assertions are checked.
- Runtime or assembly tests should compare helper-composed operations with expected LSX/LASX instruction behavior.
- Invalid immediates should fail compilation through `static_assert_*` checks.
- Build failures are likely around const trait support, missing imports in macro expansion contexts, or LLVM/backend support for the selected target features.

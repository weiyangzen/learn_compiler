# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ab948d1291b4_0001: lines 1-6251
- chunk_a4391333fb7d_0002: lines 6252-12286
- chunk_41a6807e3028_0003: lines 12287-18275
- chunk_6b8f4db73d5c_0004: lines 18276-24653
- chunk_abfc20f15fd8_0005: lines 24654-31260
- chunk_f23e4043272b_0006: lines 31261-31526

## Synthesized Findings

### chunk_ab948d1291b4_0001 lines 1-6251

# Chunk Research: chunk_ab948d1291b4_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`
Line range: 1-6251

## Scope

This chunk is the opening portion of the generated AArch64 NEON intrinsic surface in Rust `core_arch`. The file starts with a generator warning and regeneration command, allows `improper_ctypes`, conditionally imports `stdarch_test::assert_instr` for tests, and then imports the surrounding NEON module with `use super::*`.

The visible body consists almost entirely of public intrinsic wrapper functions. Each wrapper documents the matching Arm intrinsic, declares required target features, applies stability attributes, optionally declares an LLVM intrinsic through `unsafe extern "unadjusted"` with a `link_name`, and returns either that intrinsic result or a composition of lower-level SIMD helpers from the parent module.

## APIs Defined In This Chunk

### CRC and JavaScript conversion helpers

- `__crc32cd` and `__crc32d` expose 64-bit CRC32-C and CRC32 checksum rounds behind `#[target_feature(enable = "crc")]`, linking to `llvm.aarch64.crc32cx` and `llvm.aarch64.crc32x`.
- `__jcvt` exposes JavaScript floating conversion behind `#[target_feature(enable = "jsconv")]`, linking to `llvm.aarch64.fjcvtzs`.

### Absolute difference, absolute value, and add reductions

- `vabal_high_*` and `vabdl_high_*` implement high-half absolute difference accumulate/long forms for signed and unsigned 8/16/32-bit vectors. These are mostly composed from `vget_high_*`, `vabd_*`, `simd_cast`, and `simd_add`.
- `vabd_f64`, `vabdq_f64`, `vabdd_f64`, `vabds_f32`, and `vabdh_f16` expose floating absolute difference. Vector f64 forms call LLVM `fabd` intrinsics; scalar wrappers duplicate inputs into vectors and extract lane 0.
- `vabs_f64`, `vabsq_f64`, `vabs_s64`, `vabsq_s64`, and `vabsd_s64` provide absolute value. Floating forms use `simd_fabs`; vector i64 forms manually compute `neg`, compare, and `simd_select`; scalar i64 links to `llvm.aarch64.neon.abs.i64`.
- `vaddd_s64` and `vaddd_u64` are scalar wrapping additions.
- `vaddlv*` and `vaddv*` functions expose signed, unsigned, and floating add-across-vector reductions. Some call LLVM `saddlv`, `uaddlv`, or `faddv` intrinsics; others use `simd_reduce_add_ordered` and explicit casts for smaller scalar return widths.

### FAMINMAX and SHA3 bit operations

- `vamax*` and `vamin*` cover floating absolute maximum/minimum for f16/f32/f64 vector widths behind `#[target_feature(enable = "neon,faminmax")]` and the unstable `faminmax` feature, linking to LLVM `famax`/`famin` intrinsics.
- `vbcaxq_*` covers SHA3 bit clear and exclusive-or for signed and unsigned 8/16/32/64-bit 128-bit vectors behind `#[target_feature(enable = "neon,sha3")]`, with separate signed and unsigned LLVM crypto link names.

### FCMA complex add and multiply accumulate

- `vcadd_rot90*` and `vcadd_rot270*` expose floating complex add for f16, f32, and f64 vector widths. f16 variants require `neon,fp16` plus `fcma` except on ARM-specific cfg handling, and are excluded on `arm64ec`.
- `vcmla*`, `vcmlaq*`, and rotated variants for `rot90`, `rot180`, and `rot270` expose floating complex multiply-accumulate for f16/f32/f64 vector widths.
- Lane and laneq variants such as `vcmla_lane_f16`, `vcmlaq_lane_f16`, `vcmla_laneq_f32`, and their rotated forms use const generic lane parameters, validate them with `static_assert!` or `static_assert_uimm_bits!`, reinterpret complex element groups as u32/u64 lanes, duplicate the selected lane, reinterpret back to floating vectors, and then call the base `vcmla*` operation.
- Little-endian FCMA wrappers call the LLVM intrinsic directly. Big-endian alternatives reverse vector lane order with `simd_shuffle!` before and after the intrinsic call so that Rust lane semantics match Arm intrinsic behavior.

### Comparisons

- Absolute floating compare families `vcage*`, `vcagt*`, `vcale*`, and `vcalt*` return unsigned mask vectors or scalar integer masks. Greater/equal and greater-than forms link to LLVM `facge`/`facgt`; less/equal and less-than wrappers often swap arguments and call the greater form.
- Equality families `vceq*`, `vceqz*`, and scalar `vceqd*`/`vceqs*` cover f16/f32/f64, signed/unsigned integer, and polynomial 64-bit vectors. Many vector forms use `simd_eq`; zero forms construct typed zero vectors and `transmute` them to the public vector alias before comparing.
- Greater/equal, greater-than, less/equal, less-than, and zero-comparison families `vcge*`, `vcgez*`, `vcgt*`, `vcgtz*`, `vcle*`, `vclez*`, `vclt*`, and `vcltz*` return unsigned mask vectors or scalar masks. They use `simd_ge`, `simd_gt`, `simd_le`, or `simd_lt`, with scalar wrappers duplicating inputs into vectors or transmuting scalar integer values through one-lane vector forms.

### Lane insertion and vector construction

- `vcombine_f64` joins two `float64x1_t` values into `float64x2_t`; the big-endian version shuffles the result back into logical lane order.
- `vcopy_lane_*`, `vcopy_laneq_*`, `vcopyq_lane_*`, and `vcopyq_laneq_*` cover lane insertion among same-width, narrow-to-wide, and wide-to-wide vectors for f32/f64, signed and unsigned integers, and polynomial types. They validate const lane indexes, then compose `vget*_lane_*` and `vset*_lane_*` helpers. Some 64-bit one-lane forms are no-ops after validating lane 0; selected p64 wide forms use `simd_extract!` and `simd_insert!` with endian-specific shuffles.
- `vcreate_f64` reinterprets a `u64` bit pattern as a one-lane f64 vector.

### Conversions

- `vcvt_f32_f64`, `vcvt_f64_f32`, `vcvt_f64_s64`, `vcvtq_f64_s64`, `vcvt_f64_u64`, and `vcvtq_f64_u64` are vector type conversions mostly implemented by `simd_cast`.
- `vcvt_high_f16_f32`, `vcvt_high_f32_f16`, `vcvt_high_f32_f64`, and `vcvt_high_f64_f32` convert the high half of a source vector or combine a lower-half input with converted high lanes.
- Fixed-point conversion families `vcvt_n_*` use const generic scale `N`, validate `1 <= N <= 64`, and call LLVM fixed-point conversion intrinsics such as `vcvtfxs2fp`, `vcvtfxu2fp`, `vcvtfp2fxs`, and `vcvtfp2fxu`.
- Saturating float-to-integer conversions `vcvt_s64_f64`, `vcvtq_s64_f64`, `vcvt_u64_f64`, and `vcvtq_u64_f64` link to LLVM `fptosi.sat` and `fptoui.sat` intrinsics.
- Rounding-to-nearest-away conversions `vcvta_*` cover vector f16/f32/f64 to signed and unsigned integer vectors, and scalar `vcvtah_*`, `vcvtas_*`, and `vcvtad_*` cover f16/f32/f64 to integer scalars.
- The chunk ends after `vcvts_f32_s32` and begins the attributes for `vcvth_f16_s16`; the full `vcvth_f16_s16` body continues past the requested range.

## Control Flow

Control flow is intentionally shallow. Each public function is a leaf wrapper except where it delegates to a helper intrinsic wrapper in the same module. The dominant patterns are:

- Direct LLVM intrinsic call: define a private extern function with a target-dependent `link_name`, call it once in an unsafe block, and return its result.
- Helper composition: build a result from existing public helpers such as `vget_high_*`, `vdup_n_*`, `vget_lane_*`, `vset_lane_*`, `vreinterpret*`, and `vdup*_lane*`.
- SIMD primitive composition: use compiler SIMD operations including `simd_cast`, `simd_add`, `simd_fabs`, `simd_neg`, `simd_select`, `simd_reduce_add_ordered`, comparisons, `simd_shuffle!`, `simd_extract!`, and `simd_insert!`.
- Compile-time dispatch by `cfg(target_endian)`: several public names are defined twice with mutually exclusive little-endian and big-endian cfgs.
- Compile-time validation of immediate operands: const generic lane indexes and fixed-point scale parameters are checked with `static_assert!` or `static_assert_uimm_bits!` before code generation.

There is no runtime branching or mutable shared control state in this chunk.

## State And Invariants

- The file is generated from `crates/stdarch-gen-arm/spec/`; local hand edits would be overwritten and should be made in the generator/spec source.
- All functions are `pub fn` intrinsic APIs and most are `#[inline]`.
- Safety-sensitive implementation details are contained inside safe public wrappers. The wrappers rely on correct target feature gating, vector ABI layout, and LLVM intrinsic signatures.
- Target feature attributes are part of the API contract: `crc`, `jsconv`, `neon`, `fp16`, `fcma`, `sha3`, and `faminmax` appear in this chunk.
- Stability attributes split the surface among stable `neon_intrinsics`, `stdarch_aarch64_crc32`, `stdarch_aarch64_jscvt`, `stdarch_neon_sha3`, `stdarch_neon_fp16`, and unstable `stdarch_neon_f16`, `stdarch_neon_fcma`, and `faminmax`.
- `#[cfg(not(target_arch = "arm64ec"))]` excludes several f16 and FCMA APIs on ARM64EC.
- Immediate lane invariants are encoded in const generic assertions. Invalid lane constants are intended to fail at compile time rather than produce runtime checks.
- Big-endian variants preserve logical lane ordering by explicit shuffles around operations whose LLVM intrinsic semantics are expressed in physical lane order.

## Dependencies

- Parent module imports through `use super::*` supply vector type aliases (`int8x16_t`, `float64x2_t`, `poly64x2_t`, etc.), scalar aliases such as `f16`, helper intrinsics such as `vget_lane_*`, `vdup_n_*`, `vset_lane_*`, `vreinterpret*`, and assertion macros.
- Rust compiler SIMD intrinsics/macros used here include `simd_cast`, `simd_add`, `simd_fabs`, `simd_neg`, `simd_ge`, `simd_gt`, `simd_le`, `simd_lt`, `simd_eq`, `simd_select`, `simd_reduce_add_ordered`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, and `transmute`.
- LLVM AArch64 intrinsic symbols are linked with `link_name` under `any(target_arch = "aarch64", target_arch = "arm64ec")`. The signatures must match LLVM expectations exactly.
- Test builds depend on `stdarch_test::assert_instr` and expected instruction mnemonics such as `crc32cx`, `fjcvtzs`, `sabal2`, `fabd`, `famax`, `bcax`, `fcadd`, `fcmla`, `fcmeq`, `fcmge`, `mov`, and `fcvtas`.
- Documentation links point to Arm's intrinsic reference for each public function.

## Risks

- Generated-code drift is the main maintenance risk. Fixes in this file must instead be applied to the stdarch generator/spec or they will not survive regeneration.
- Extern LLVM intrinsic bindings are ABI-sensitive. A wrong vector type, return type, `link_name`, or feature gate would compile into incorrect code or fail during codegen.
- Endianness-specific duplicate definitions are easy to regress because little-endian paths are direct but big-endian paths add lane-reversal shuffles. Tests often assert instructions only under little-endian cfgs, so big-endian behavior needs separate scrutiny.
- Many wrappers are safe functions containing unsafe internals. Any unsound assumption about vector layout, `transmute`, lane extraction/insertion, or target features leaks through a stable public API.
- Scalar wrappers that use vector duplicate/extract paths must preserve Arm scalar mask conventions exactly, including all-ones unsigned mask returns.
- Const-generic lane and scale assertions are part of the behavior. Changing assertion ranges would alter compile-time diagnostics and accepted intrinsic calls.
- Some APIs are unstable or architecture-excluded, especially f16, FCMA, and FAMINMAX. Changes need to respect feature gates and tracking issues.
- The visible chunk ends mid-definition for the next intrinsic, so a per-file merge must reconcile this boundary before treating conversion-family coverage as complete.

## Unresolved Cross-Chunk References

- `vcvth_f16_s16` starts at the end of this chunk and continues into the next chunk. Its full body, stability, and any following conversion-family patterns are outside this report's range.
- Many helper functions called here are defined elsewhere in the parent NEON module or in later portions of this generated file, including `vabd_*`, `vget_high_*`, `vdup_n_*`, `vget_lane_*`, `vset_lane_*`, `vdup*_lane*`, and the `vreinterpret*` families.
- This chunk references generator inputs under `crates/stdarch-gen-arm/spec/`, but the generator/spec files are outside the requested source range.
- The complete API ordering and whether all type-width families are exhaustive can only be confirmed by later chunks of `generated.rs`.


### chunk_a4391333fb7d_0002 lines 6252-12286

# Chunk Research: chunk_a4391333fb7d_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`
Line range: 6252-12286

## Scope and Boundary Notes

This chunk is a generated AArch64 NEON intrinsic slice. It starts in the attribute block for `vcvth_f16_s16` and ends inside the body of `vmaxvq_f32`; the complete `vmaxvq_f32` closing lines and the following maximum-reduction family continue just after this chunk. Most items are one-function wrappers that either lower directly to LLVM AArch64 intrinsics through `unsafe extern "unadjusted"` declarations, compose other NEON wrappers, or use portable SIMD compiler intrinsics/macros such as `simd_shuffle!`, `simd_div`, `simd_fma`, `simd_neg`, `simd_insert!`, `transmute`, and `crate::ptr::read_unaligned`.

## APIs Covered

The visible public APIs are all `pub fn` or `pub unsafe fn` intrinsic wrappers with generated documentation, target-feature annotations, stability attributes, and test-only `assert_instr` expectations.

- Lines 6252-6564 cover scalar FP16 conversion APIs: `vcvth_f16_{s16,s32,s64,u16,u32,u64}`, fixed-point const-generic `vcvth_n_*` conversions between integer and `f16`, and scalar `f16` to signed/unsigned integer conversions. Some simple conversions use Rust `as`; scaled fixed-point variants call LLVM `vcvtfx{s,u}2fp` or `vcvtfp2fx{s,u}` intrinsics.
- Lines 6574-7643 cover vector and scalar float-to-integer conversion APIs for rounding toward minus infinity (`vcvtm*`), nearest/ties-even (`vcvtn*`), and plus infinity (`vcvtp*`) across FP16, FP32, and FP64 forms. FP16 scalar APIs are unstable under `stdarch_neon_f16`; vector FP16 forms are stable under `stdarch_neon_fp16`; FP32/FP64 NEON forms are stable since `1.59.0`.
- Lines 7659-7882 cover scalar fixed-point conversions for FP32/FP64 (`vcvts_*`, `vcvtd_*`) and narrowing conversion to lower precision with rounding to odd (`vcvtx_*`).
- Lines 7892-7948 cover `vdiv*` division wrappers for FP16, FP32, FP64 vectors and scalar `vdivh_f16`.
- Lines 7958-8389 cover duplicate/extract-lane helpers: `vdup*_lane*`, `vdupq*_lane*`, `vdupb_*`, `vduph_*`, `vdups_*`, and `vdupd_*`. Many are scalar extract aliases implemented through `vget_lane_*`/`vgetq_lane_*`; q-lane forms use endian-specific `simd_shuffle!`.
- Lines 8399-8511 cover SHA3 `veor3q_*` three-way XOR wrappers for signed and unsigned 8/16/32/64-bit vectors, requiring `neon,sha3`.
- Lines 8529-8570 cover `vextq_f64` and `vextq_p64` vector extraction from two 128-bit vectors, with endian-specific shuffle implementations.
- Lines 8585-9846 cover fused multiply-add/subtract families: `vfma*`, `vfmaq*`, scalar `vfma{s,d,h}*`, FP16 widening FMLAL/FMLSL low/high forms, lane and laneq variants, and `vfms*` subtract forms. FP16 long forms require `neon,fp16` plus `fhm` outside `target_arch = "arm"`.
- Lines 9856-9915 cover `vget_high_f64`, `vget_low_f64`, and `vgetq_lane_f64`, implemented with endian-aware shuffles/extracts.
- Lines 9931-11302 cover unsafe load APIs: `vld1*` simple loads for FP, integer, and polynomial vector types; `vld1*_x{2,3,4}` tuple loads; `vld2*`, `vld3*`, and `vld4*` duplicate, lane, and q-load forms for visible FP64/S64/U64/P64 and some q S8/U8/P8 lane forms. Implementations mix `read_unaligned`, LLVM `ld*r`/`ld*lane`/`ld*` intrinsics, `deinterleaving_load!`, and type-punning wrappers via `transmute`.
- Lines 11315-11409 cover unsafe RCpc acquire lane loads `vldap1*` for 64-bit integer, unsigned, float, and polynomial types. These require `neon,rcpc3`, `target_has_atomic = "64"`, and are unstable under `stdarch_neon_feat_lrcpc3`.
- Lines 11422-12042 cover unstable LUT intrinsics `vluti2*` and `vluti4q*` for 2-bit and 4-bit table lookup, using either direct LLVM `vluti*` intrinsics for signed base forms or `transmute` aliases for unsigned, polynomial, and FP16 views.
- Lines 12052-12286 begin maximum APIs: vector max `vmax_f64`, `vmaxq_f64`, scalar `vmaxh_f16`; maximum-number `vmaxnm*`; horizontal maximum-number reductions `vmaxnmv*`/`vmaxnmvq*`; and horizontal max `vmaxv_f16`, `vmaxvq_f16`, `vmaxv_f32`, and partially visible `vmaxvq_f32`.

## Control Flow

There is no dynamic branching or shared runtime dispatcher in this chunk. Control flow is local and inlined:

- Direct cast wrappers return `a as T` or scalar arithmetic such as `a / b`.
- Direct intrinsic wrappers declare a local `unsafe extern "unadjusted"` function with an LLVM `link_name`, then immediately call it in an unsafe block.
- Composition wrappers validate const-generic lane or scale arguments with `static_assert!` or `static_assert_uimm_bits!`, extract or duplicate lanes with existing wrappers, then call a base intrinsic wrapper.
- Big-endian variants reorder vectors before and after LLVM calls or shuffles to preserve source-level lane semantics. Little-endian variants usually call the LLVM intrinsic directly or use a single `simd_shuffle!`.
- Unsafe load wrappers assume caller-provided pointer validity and either read unaligned memory as a vector/tuple type, call an LLVM load intrinsic, or reinterpret another load wrapper's result.
- RCpc acquire lane loads build an `AtomicI64` from the raw pointer, perform an acquire load, then insert the loaded scalar into the requested lane.

## State and Invariants

The chunk defines no persistent state. Important invariants are compile-time and type-level:

- `#[target_feature]` gates each wrapper to the required CPU feature set: mostly `neon`, with `fp16`, `sha3`, `aes`, `fhm`, `rcpc3`, or `lut` where required.
- `#[cfg(not(target_arch = "arm64ec"))]` excludes many FP16 scalar/vector wrappers from Arm64EC.
- `#[cfg(target_endian = "...")]` creates separate implementations for lane-sensitive operations on little- and big-endian targets.
- Const-generic immediates are constrained before use. Examples include fixed-point scale ranges such as `N >= 1 && N <= 16/32/64`, lane width checks with `static_assert_uimm_bits!`, and singleton-lane checks like `LANE == 0`.
- Tuple load wrappers rely on tuple vector structs such as `float64x2x4_t` exposing `.0`, `.1`, `.2`, and `.3` fields in the same generated module/type definitions outside this chunk.

## Dependencies

Internal dependencies visible in this chunk include:

- Vector/scalar type aliases and tuple structs: `float16x*_t`, `float32x*_t`, `float64x*_t`, `int*`, `uint*`, `poly*`, and scalar polynomial aliases `p8`, `p16`, `p64`.
- Local NEON helpers defined in this file outside or inside the range: `vget_lane_*`, `vgetq_lane_*`, `vdup_n_*`, `vdupq_n_*`, `vdup_lane_f16`, `vdup_laneq_f16`, `vdupq_lane_f16`, `vdupq_laneq_f16`, `vcombine_f32`, `vdup_n_f64`, `vdupq_n_f64`, base `vfma_f16`/`vfmaq_f16`/`vfma_f32`/`vfmaq_f32`, and base `vfms_f16`/`vfmsq_f16`/`vfms_f32`/`vfmsq_f32`.
- Compiler/SIMD macros and intrinsics: `simd_shuffle!`, `simd_div`, `simd_fma`, `simd_neg`, `simd_insert!`, `transmute`, `static_assert!`, `static_assert_uimm_bits!`, and `crate::core_arch::macros::deinterleaving_load!`.
- Standard/core APIs: `crate::ptr::read_unaligned`, `crate::sync::atomic::AtomicI64::from_ptr`, and `crate::sync::atomic::Ordering::Acquire`.
- LLVM AArch64 intrinsics referenced by link name, including `llvm.aarch64.neon.fcvt*`, `vcvtfx*`, `fmax*`, `fmlal*`, `fmlsl*`, `ld*r`, `ld*lane`, `vluti*`, and `llvm.aarch64.crypto.eor3*`.

## Risks and Correctness Concerns

- Unsafe FFI signatures must exactly match LLVM intrinsic ABI expectations. A mismatch in vector type, lane immediate type, pointer type, or return tuple struct would be a miscompile risk.
- Many APIs use `transmute` to alias signed implementations for unsigned, polynomial, or floating-point views. This is concise but depends on identical layout for the source and destination vector/tuple types.
- Pointer-taking loads are declared `unsafe` but their generated safety docs only say "Neon intrinsic unsafe"; callers must still satisfy validity, alignment/size where required by the hardware intrinsic, aliasing, atomic provenance for `vldap1*`, and memory initialization requirements.
- `read_unaligned(ptr.cast())` tuple/vector loads depend on Rust layout compatibility with the intended NEON register tuple. This is especially important for `vld1*_xN` and non-interleaving `vld{2,3,4}_f64` helpers.
- Endian-specific implementations are easy to regress because they manually reverse inputs and outputs around shuffles or LLVM calls. The chunk includes multiple duplicate function names under mutually exclusive endian cfgs.
- FP conversion semantics differ by rounding mode and NaN/saturation behavior. Wrappers implemented with Rust `as` must continue to match the intended instruction/asserted lowering semantics for the stabilized Rust version and target.
- Test expectations use `cfg_attr(test, assert_instr(...))`; some have endian or target-env exclusions. Missing tests on excluded configurations may hide differences in generated code.
- The LUT and RCpc APIs are unstable (`issue = "138050"` and `issue = "none"` respectively), so their ABI, feature naming, and instruction expectations are more likely to change.

## Unresolved Cross-Chunk References

- The opening attributes for `vcvth_f16_s16` begin before line 6252, so complete documentation/stability context for the first item is partly in the previous chunk.
- Base helpers and many composed targets are outside this range, including `vfma_f16`, `vfmaq_f16`, `vfma_f32`, `vfmaq_f32`, `vfms_f16`, `vfmsq_f16`, `vfms_f32`, `vfmsq_f32`, `vdup_n_*`, `vdupq_n_*`, `vget_lane_*`, and most type definitions.
- The `vmaxvq_f32` function begins in this chunk but its closing body is after line 12286; subsequent max APIs such as `vmaxvq_f64` and integer horizontal max reductions continue in the next chunk.
- The generated-file machinery that produces these wrappers, the tuple vector type layout definitions, and the `assert_instr` test harness are outside this chunk and should be checked at merged-file or adjacent-chunk level.


### chunk_41a6807e3028_0003 lines 12287-18275

# Chunk Research: chunk_41a6807e3028_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`
Line range: 12287-18275

## Scope And Purpose

This chunk is a generated AArch64 NEON intrinsic implementation slice. It exposes many public Rust wrappers for Arm NEON operations, mostly by delegating to LLVM AArch64 NEON intrinsics, Rust portable SIMD operations, or previously defined lower-level NEON wrappers.

The range starts inside the tail of the preceding `vmaxvq_f32` implementation and then covers:

- Horizontal max/min reductions and floating-point minimum-number variants.
- Multiply, multiply-accumulate, multiply-subtract, widening/narrowing move, and polynomial multiply helpers.
- Floating-point extended multiply (`vmulx*`) and scalar/vector negation.
- Pairwise add/max/min families with endian-specific implementations.
- Saturating absolute value, add, negate, doubling multiply, rounding multiply, shift, and narrow families.

All visible exported functions are `#[inline]` and target AArch64 NEON-related CPU features via `#[target_feature]`. Most are stable under `neon_intrinsics`; RDM functions use `rdm_intrinsics`; fp16-only functions are either stable under `stdarch_neon_fp16` or still unstable under `stdarch_neon_f16`.

## APIs And Exported Surface

The chunk exports public intrinsic functions whose names mirror Arm C intrinsic names. Important API groups include:

- Lines 12287-12413: tail of `vmaxvq_f32`, then `vmaxvq_f64` and integer horizontal maximum reductions `vmaxv_*` / `vmaxvq_*` for signed and unsigned 8/16/32-bit vectors.
- Lines 12422-12783: `vmin_f64`, `vminq_f64`, `vminh_f16`, `vminnm*`, `vminnmv*`, `vminv*`, and integer `vminv_*` / `vminvq_*` horizontal minimum reductions.
- Lines 12792-13245: floating multiply-add/subtract `vmla*_f64`, `vmls*_f64`, plus high-half widening multiply-add and multiply-subtract families `vmlal_high_*` and `vmlsl_high_*`, including lane, laneq, scalar, signed, and unsigned forms.
- Lines 13256-13361: high-half widen and narrow move helpers `vmovl_high_*` and `vmovn_high_*`.
- Lines 13370-14145: floating multiply and extended multiply families: `vmul*_f64`, `vmul*_f16`, scalar lane helpers, `vmull_high_*`, `vmull_high_p*`, `vmull_p64`, `vmulx*`, `vmulxs_*`, `vmulxd_*`, and fp16 scalar `vmulxh_*`.
- Lines 14155-14201: negation helpers `vneg_f64`, `vnegq_f64`, `vneg_s64`, `vnegq_s64`, `vnegd_s64`, and fp16 `vnegh_f16`.
- Lines 14210-16050: pairwise operations `vpadd*`, `vpmax*`, `vpmaxnm*`, `vpmin*`, and `vpminnm*`, with duplicate public names guarded by mutually exclusive `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`.
- Lines 16069-16243: saturating absolute and add scalar/vector wrappers `vqabs*` and `vqadd*`.
- Lines 16260-16884: signed saturating doubling multiply accumulate/subtract/long/high/scalar helpers `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, and `vqdmull*`.
- Lines 16900-17135: saturating narrow move and saturating negate helpers `vqmovn_high_*`, `vqmovn*`, `vqmovun*`, and `vqneg*`.
- Lines 17145-17653: RDM feature functions `vqrdmlah*`, `vqrdmlsh*`, and `vqrdmulh*`.
- Lines 17662-18275: saturating rounding shift and saturating shift/narrow helpers `vqrshl*`, `vqrshrn*`, `vqrshrun*`, `vqshl*`, `vqshlu*`, `vqshrn_high_*`, and `vqshrnd_n_s64`.

The functions use const generic lane or shift parameters where the hardware instruction requires an immediate. These parameters are constrained with `static_assert!` or `static_assert_uimm_bits!`, and many functions retain `#[rustc_legacy_const_generics(...)]` for compatibility with the historical intrinsic call syntax.

## Control Flow

Runtime control flow is shallow. Each public wrapper performs one of a small set of patterns:

- Declare an `unsafe extern "unadjusted"` LLVM intrinsic binding with an AArch64 `link_name`, then call it immediately.
- Use Rust SIMD operators such as `simd_reduce_max`, `simd_reduce_min`, `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_cast`, `simd_shuffle!`, or `simd_reduce_add_ordered`.
- Compose existing intrinsics by extracting high lanes with `vget_high_*`, duplicating scalar or lane values with `vdup*`, calling a low-half/widening/narrowing helper, then combining results with `vcombine_*`.
- For scalar forms, duplicate the scalar into a vector, call the vector intrinsic, and extract lane 0.

Compile-time configuration is significant. Big-endian pairwise functions reverse lane order before and after the operation to preserve Rust/Arm lane semantics, while little-endian versions generally call the LLVM intrinsic or direct SIMD shuffle pattern. fp16 functions are excluded on `target_arch = "arm64ec"`. Some instruction assertions are gated to little-endian or non-MSVC test targets.

## State And Data Effects

These functions do not maintain module-local mutable state and do not perform I/O. Their observable effects are pure value transformations on scalar and vector inputs, subject to target CPU feature requirements and the exact arithmetic semantics of Arm NEON instructions.

Important semantic state carried through values includes:

- Floating-point NaN behavior differences between ordinary min/max (`fmin`, `fmax`) and minimum/maximum-number variants (`fminnm`, `fmaxnm`).
- Saturation behavior for `vq*` families, including signed, unsigned, signed-to-unsigned, rounding, doubling, narrowing, and high-half forms.
- Lane numbering and vector layout, especially for lane-immediate wrappers and big-endian pairwise implementations.
- High-half operation semantics for `*_high_*` functions, where only the upper half of 128-bit operands is consumed and combined with an accumulator or low-half destination.
- Immediate shift bounds, which vary by element width and are enforced at compile time.

## Dependencies And Integration Points

The chunk depends on definitions provided earlier in the same module or surrounding `core_arch` infrastructure:

- NEON vector/scalar type aliases such as `float64x2_t`, `int16x8_t`, `uint32x4_t`, `poly64x2_t`, `p64`, `p128`, and `f16`.
- Rust SIMD intrinsics and macros: `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_cast`, `simd_reduce_*`, `simd_shuffle!`, and `transmute`.
- Assertion and compatibility helpers: `static_assert!`, `static_assert_uimm_bits!`, and `#[rustc_legacy_const_generics]`.
- Neighboring NEON wrappers outside or earlier in the file, including `vdup*`, `vget_lane*`, `vgetq_lane*`, `vget_high_*`, `vcombine_*`, low-half `vmlal_*`, `vmlsl_*`, `vmull_*`, `vqadd*`, `vqsub*`, `vqdmull*`, `vqmovn*`, `vqmovun*`, `vqshl*`, `vqrshrn*`, and `vqshrn*`.
- LLVM AArch64 intrinsic symbols such as `llvm.aarch64.neon.fmin*`, `fmax*`, `fmulx*`, `pmull64`, `sqabs`, `sqadd`, `sqdmull*`, `sqrdmlah*`, `sqrdmlsh*`, `sqshl`, and `sqshrn`.

Feature dependencies are encoded directly with attributes: most APIs require `neon`, fp16 APIs require `neon,fp16`, polynomial 64-bit multiply requires `neon,aes`, and RDM rounding multiply accumulate/subtract APIs require `rdm`.

## Risks And Failure Modes

- Boundary truncation: the range starts inside the preceding `vmaxvq_f32` function, so its doc attributes and function signature are outside this chunk.
- Boundary truncation at the end: the chunk ends after `vqshrnd_n_s64`; the unsigned sibling `vqshrnd_n_u64` starts immediately afterward and is outside this report.
- Lane immediate correctness is critical. Wrong `static_assert_uimm_bits!` widths or lane extraction helpers would compile for some calls but select the wrong hardware lane.
- Big-endian paths are more fragile than little-endian paths because they manually reverse vectors around pairwise operations. Any missing reversal would produce lane-order bugs without changing types.
- Many scalar `vq*` wrappers depend on duplicate-call-and-extract idioms. If the vector helper has different scalar codegen or saturation behavior than the intended scalar LLVM intrinsic, the wrapper could be semantically or performance sensitive.
- Saturating, rounding, doubling, and narrowing instructions have edge-case behavior around signed minimum values, overflow, and shift bounds. The wrappers rely on LLVM/Arm semantics and compile-time immediate checks rather than local software emulation.
- fp16 APIs have mixed stability and target exclusions. Callers must account for unstable `stdarch_neon_f16` APIs and the `arm64ec` exclusion.
- `#[cfg_attr(test, assert_instr(...))]` verifies expected code generation only under specific test configurations; some endian, target-env, or feature combinations are not asserted in the same way.

## Unresolved Cross-Chunk References

- The complete `vmaxvq_f32` implementation begins before line 12287.
- The `vqshrnd_n_u64` and following saturating shift-right narrow APIs continue after line 18275.
- Type aliases, imports, SIMD helper macros, assertion macros, and most base vector intrinsics are declared outside this line range.
- The generated source provenance and any script/template that produced these wrappers are outside this chunk.
- Cross-file consumers in `stdarch` tests and public `core::arch::aarch64` re-exports are outside this chunk, so this report does not verify call-site coverage or merged API documentation.


### chunk_6b8f4db73d5c_0004 lines 18276-24653

# Chunk Research: chunk_6b8f4db73d5c_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`

Line range: 18276-24653

## Scope

This chunk is a generated portion of the AArch64 NEON intrinsic surface in `core_arch`. It starts in the middle of the saturating shift-right-narrow family and ends at the beginning of the `vst1_f32` store wrapper. The visible APIs are almost entirely `#[inline]` Rust wrappers for Arm intrinsics, with `#[target_feature]`, stability attributes, const-generic immediate checks, endian-specific overloads, and calls into LLVM intrinsics or shared SIMD helper macros.

The public API families covered here are:

- Saturating shift/narrow and subtract wrappers: `vqshr*`, `vqshrun*`, `vqsub*`.
- Table lookup and extended table lookup: private `vqtbl{1..4}`/`vqtbx{1..4}` LLVM bridges plus public signed, unsigned, and polynomial wrappers.
- Crypto and bit operations: `vrax1q_u64`, SHA512, SM3, SM4, `vrbit*`.
- Reciprocal and reciprocal-square-root estimates/steps/exponents: `vrec*`, `vrsqrt*`.
- Large reinterpret group between `f64`, `f16`, integer, polynomial, and `p128` vector types.
- Floating rounding families: `vrnd32*`, `vrnd64*`, `vrnd*`, `vrnda*`, `vrndi*`, `vrndm*`, `vrndn*`, `vrndp*`, `vrndx*`.
- Rounding shift/narrow, shift long/high, shift-left-insert, shift-right-insert: `vrsh*`, `vsh*`, `vsli*`, `vsri*`, scalar `vslid*`/`vsrid*`.
- FP8 scale, unsigned saturating add of signed values, square root, and first visible store wrappers.

## API Shape

Most functions are public intrinsic wrappers with a predictable structure: documentation links to Arm's intrinsic reference, `#[target_feature(enable = "...")]`, optional `#[cfg]`/`#[cfg_attr(test, assert_instr(...))]`, stability metadata, a small amount of validation or type conversion, and then either a direct LLVM intrinsic call or a call to another local wrapper.

The chunk uses several implementation styles:

- Direct LLVM bridges through `unsafe extern "unadjusted"` and `link_name`, for example scalar/vector saturating subtract, table lookup, reciprocal estimate, crypto, rounding-to-32/64, SM3/SM4, `vsli`, and `vsqadd`.
- Safe-looking public wrappers around unsafe internals, where immediates are constrained with `static_assert!` or `static_assert_uimm_bits!` before passing const generics to a lower-level intrinsic.
- Lane-scalar wrappers that duplicate a scalar into a vector, call a vector intrinsic, then extract lane 0, for example `vqshrnh_n_s16`, `vqsubb_s8`, and `vsqaddb_u8`.
- Type-family aliases implemented through `transmute`, especially unsigned and polynomial forms that reuse signed implementations, reinterpret casts, and scalar 64-bit wrappers around vector forms.
- Endian-specific overloads selected with `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`.
- Pure Rust SIMD helper calls such as `simd_bitreverse`, `simd_trunc`, `simd_round`, `simd_floor`, `simd_ceil`, `simd_round_ties_even`, `simd_fsqrt`, `simd_insert!`, and `simd_shuffle!`.
- Unsafe store wrappers at the end that use `crate::ptr::write_unaligned(ptr.cast(), a)`.

Several families are gated beyond baseline NEON:

- `sha3`: `vrax1q_u64` and SHA512 wrappers.
- `sm4`: SM3 and SM4 wrappers.
- `fp16`: half-precision vector and scalar operations, usually excluded on `target_arch = "arm64ec"`.
- `frintts`: 32-bit and 64-bit floating rounding operations, unstable under `stdarch_neon_ftts`.
- `fp8`: `vscale*`, unstable under `stdarch_neon_fp8`.
- `aes`: polynomial 64-bit shift insert wrappers.

## Control Flow

The control flow is shallow and generated. Most functions validate const-generic immediates, perform zero or more casts/shuffles, call one primitive, and return the result. There are no loops, no data-dependent branches, and no mutable global state in this chunk.

The more interesting flows are:

- High-half narrow wrappers combine an existing low vector `a` with a narrowed result from a wider vector `b`, for example `vqshrun_high_n_*`, `vrshrn_high_n_*`, `vshrn_high_n_*`, and `vrsubhn_high_*`.
- Scalar narrow wrappers duplicate the scalar input into a full vector, apply the vector narrow operation, and return lane 0. This relies on the vector intrinsic having lane-independent semantics.
- `vrshrd_n_*` implements rounding right shift by calling `vrshld_*` with a negative shift count, and `vrsrad_n_*` adds the rounded-shifted value to an accumulator with `wrapping_add`.
- Table lookup wrappers use private LLVM bridge functions over `int8x16_t` register tables. Public unsigned and polynomial forms transmute table vectors into signed byte vectors and transmute the result back.
- Extended table lookup `vqtbx*` has an accumulator argument; the LLVM primitive preserves accumulator bytes where indices are out of range.
- Big-endian variants reverse the relevant vectors with `simd_shuffle!` before invoking the little-endian-oriented primitive, then reverse the result. This pattern appears in `vqtbl*`, `vqtbx*`, `vsetq_lane_f64`, SHA512, SM3, and SM4 wrappers.
- `vsri_n_s*` uses `super::shift_right_and_insert!` for signed base implementations, while unsigned and polynomial variants transmute through those signed implementations.
- `vst1_f16`, `vst1q_f16`, and `vst1_f32` are unsafe pointer stores with no internal null, alignment, or bounds checks.

## State Model

There is no persistent software state. Inputs and outputs are scalar values, vector register values, immediates encoded as const generics, or raw destination pointers for stores.

Architectural state matters in a few places:

- `#[target_feature]` encodes required CPU features. Calling these functions is only valid under those feature assumptions.
- Floating-point rounding wrappers that use "current rounding mode" depend on the hardware FP environment or LLVM's corresponding nearbyint/frint semantics.
- Saturating operations depend on architectural saturation semantics, but this chunk does not expose or update an explicit QC flag state in Rust.
- Table lookup and crypto wrappers depend on lane order. Big-endian versions actively normalize lane order around LLVM intrinsics to preserve the public API's expected element ordering.
- Unsafe stores mutate memory through caller-provided pointers.

## Dependencies

This chunk depends on declarations and helpers outside the range:

- Vector, scalar, and aggregate NEON type aliases such as `int8x16_t`, `uint8x16x4_t`, `float16x8_t`, `poly64x2_t`, `p128`, and `f16`.
- Prior/later generated intrinsic wrappers such as `vqshrn_n_*`, `vqshrun_n_*`, `vqsub_*`, `vcombine_*`, `vdup_n_*`, `vdupq_n_*`, `vget_lane_*`, `vget_high_*`, `vshll_n_*`, `vshrn_n_*`, `vrshrn_n_*`, `vrsubhn_*`, `vshl_*`, and signed base implementations reused by unsigned/polynomial wrappers.
- Compile-time validation macros: `static_assert!`, `static_assert_uimm_bits!`, and `#[rustc_legacy_const_generics]`.
- Compiler and stdarch intrinsics/macros: `simd_shuffle!`, `simd_insert!`, `transmute`, `simd_bitreverse`, `simd_trunc`, `simd_round`, `simd_floor`, `simd_ceil`, `simd_round_ties_even`, `simd_fsqrt`, and `super::shift_right_and_insert!`.
- Helper scalar f16 functions: `roundf16`, `truncf16`, `floorf16`, `ceilf16`, `round_ties_even_f16`, and `sqrtf16`.
- LLVM intrinsic names under `llvm.aarch64.neon.*`, `llvm.aarch64.crypto.*`, `llvm.aarch64.frint*`, `llvm.nearbyint.*`, and `llvm.roundeven.*`.
- Test infrastructure that recognizes `assert_instr` attributes and architecture/environment cfgs.

## Risks and Anomalies

- The chunk begins after the start of a function family. The first visible lines complete a prior `vqshrnd_n_s64` wrapper before `vqshrnd_n_u64` begins at line 18286, so the full signed scalar narrow context is in the preceding chunk.
- The chunk ends at a doc line for the next store family after `vst1_f32`; complete store coverage is in the following chunk.
- Many functions are safe Rust APIs wrapping unsafe extern calls. Correctness relies on LLVM intrinsic ABI, `extern "unadjusted"` signatures, and exact vector type layout matching.
- Big-endian shuffling is repeated manually across large table, crypto, and lane-insert families. A wrong shuffle mask or missed operand would silently produce lane-order bugs on big-endian targets.
- `transmute` is pervasive. It is intentional for bit reinterpretation, but any type-size mismatch introduced elsewhere would become a compile-time or layout-sensitive failure.
- Const-generic immediate validation differs by family: some use `static_assert_uimm_bits!`, others explicit ranges such as `N >= 1 && N <= 64` or `N >= 0 && N <= 63`. These ranges are part of the public contract and must match Arm instruction encodings.
- Some `cfg_attr(test, assert_instr(...))` expectations differ by endian or target environment. For example high-half/narrow operations often assert `*2` instructions only on little-endian targets, and some tests exclude MSVC.
- Several half-precision scalar operations are unstable and excluded on `arm64ec`, while related vector reinterpret or vector math APIs may be stable under different feature names. Consumers and documentation need to preserve those feature distinctions.
- `vrndnh_f16` is documented in this chunk as "toward minus infinity" while its intrinsic name and `frintn`/`roundeven` implementation indicate nearest ties-to-even behavior. This looks like a generated documentation inconsistency.
- `vsqadd*` performs unsigned saturating accumulation of signed values. Signed operand transmutation or wrapper reuse must not accidentally change the mixed signed/unsigned semantics.
- `vst1_*` uses unaligned writes and is marked unsafe, but its safety docs are generic. Callers must still provide valid writable memory for the full vector width.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to document the complete `vqshrnd_n_s64` implementation and the earlier saturating shift/narrow family that this chunk continues.
- The following chunk is needed to document the remainder of the `vst1*` store family and any matching load/store aggregate patterns.
- Definitions for helper macros, type aliases, `f16` helper functions, and many reused base intrinsics are outside this chunk and must be resolved by other reports before a whole-file dependency graph is complete.
- The generation source for `generated.rs` is not visible here. Any systematic issue, especially documentation text, endian shuffles, or repeated wrapper patterns, likely needs to be fixed in the generator rather than by editing this file directly.


### chunk_abfc20f15fd8_0005 lines 24654-31260

# Chunk Research: chunk_abfc20f15fd8_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`  
Line range: 24654-31260

## Scope

This chunk is a generated AArch64 NEON intrinsic slice in Rust's `core_arch` implementation. It starts at the documentation and body for `vst1q_f32` and ends inside the big-endian implementation of `vzip2q_u16`; the preceding `vst1_f32` function ends immediately before this range, and the next `vzip2_u32` family starts immediately after it.

The visible APIs are public NEON intrinsics for stores, store-release lane stores, subtraction variants, table lookup and table-extension lookup, transpose/unzip/zip vector rearrangements, bit-test compares, signed saturating accumulate of unsigned values, and SHA3 `vxarq_u64`. Most functions are thin wrappers around Rust SIMD intrinsics, LLVM AArch64 intrinsics, atomic stores, or other NEON helpers.

## API Surface

The chunk exports stable or unstable `pub fn`/`pub unsafe fn` items with `#[target_feature]` gates and test-only expected-instruction attributes:

- `vst1*`, `vst1*_x2/_x3/_x4`, `vst1*_lane*`: single-register and multiple-register stores for `f32`, `f64`, signed/unsigned integer, and polynomial vectors. The simple `vst1*` functions use unaligned stores; `f64` multi-register variants call LLVM `st1xN` intrinsics; lane variants either extract and store a lane or call LLVM `stNlane` intrinsics.
- `vst2*`, `vst3*`, `vst4*`: interleaved stores for 2, 3, and 4 structures. Some scalar-width `f64` structures use `core::ptr::write_unaligned`, q-form `s64`/`f64` stores use `crate::core_arch::macros::interleaving_store!`, and unsigned/polynomial wrappers generally forward through signed versions with `transmute`.
- `vstl1*_lane_*`: unstable RCpc3 store-release lane intrinsics for 64-bit float, signed, unsigned, and polynomial lanes. These are gated by `#[target_feature(enable = "neon,rcpc3")]`, `#[cfg(target_has_atomic = "64")]`, and `stdarch_neon_feat_lrcpc3`.
- `vsub*`, `vsubl_high_*`, `vsubw_high_*`: subtract operations for scalar/vector `f64`, scalar `i64`/`u64`, unstable scalar `f16`, and high-half long/wide subtracts for signed and unsigned integer vectors.
- `vtbl*` and `vtbx*`: table lookup and extended table lookup for signed, unsigned, and polynomial 8-bit vector tables with 1-4 source registers.
- `vtrn1*`/`vtrn2*`: transpose vector halves for `f16`, `f32`, `f64`, integer, unsigned, and polynomial vector types.
- `vtst*` and `vtstd*`: bitwise test-bits-nonzero comparisons for 64-bit vector and scalar forms.
- `vuqadd*`: signed saturating accumulate of unsigned values for vector and scalar forms.
- `vuzp1*`/`vuzp2*`: unzip vector halves for the same broad type families as transpose.
- `vxarq_u64`: SHA3-gated exclusive-or-and-rotate with a 6-bit immediate.
- `vzip1*`/`vzip2*`: zip vector halves; this range includes all `vzip1` variants and the beginning of `vzip2`, ending at `vzip2q_u16`.

## Control Flow

The functions are mostly straight-line wrappers:

1. Public intrinsic functions validate compile-time immediates where relevant via `static_assert!` or `static_assert_uimm_bits!`.
2. The body either calls a Rust SIMD intrinsic/macro, calls an `unsafe extern "unadjusted"` LLVM intrinsic declared locally, forwards to another typed wrapper through `transmute`, or performs a raw/atomic store.
3. Endian-specific rearrangement functions are duplicated under `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`. Little-endian versions generally perform one direct `simd_shuffle!`; big-endian versions reverse both inputs, apply the logical shuffle, then reverse the return vector.
4. Test-only `#[cfg_attr(test, assert_instr(...))]` attributes encode expected AArch64 instruction selection but do not affect runtime behavior.

The only non-trivial data-dependent selection in this range appears in `vtbx*`: it uses `simd_select` to keep original destination lanes when table indices are outside the valid table size, while delegating in-range lanes to `vqtbx*` helpers. The rest of the chunk has no loops, allocation, dynamic dispatch, or persistent state.

## State And Safety

The chunk does not define long-lived state. State effects are caller-visible through stores and returned SIMD values:

- Store intrinsics mutate memory at caller-provided raw pointers. Safety depends on the pointer being valid for the number and type of elements stored, despite many bodies intentionally using unaligned writes or pointer casts.
- Lane store functions restrict `LANE` at compile time. Scalar single-lane forms require `LANE == 0`; q-form 64-bit lane operations accept one bit, and q-form 8-bit lane operations accept four bits.
- Store-release lane intrinsics cast `*mut i64` to `*mut crate::sync::atomic::AtomicI64`, extract a lane using `vget_lane_s64`/`vgetq_lane_s64`, and perform `Ordering::Release` stores. The pointer safety documentation references `core::ptr::write`, but the implementation additionally relies on valid atomic access to the destination.
- Arithmetic and rearrangement intrinsics are pure with respect to Rust memory, aside from any assumptions and UB boundaries inherited from `unsafe` SIMD operations and `transmute` calls.
- Several APIs are conditionally unstable or target-restricted: `f16` arithmetic/rearrangement uses FP16 gates and excludes `arm64ec`; SHA3 `vxarq_u64` requires `sha3`; `p64` store variants use `neon,aes`; RCpc3 store-release APIs require atomics and `rcpc3`.

## Dependencies

This chunk depends on surrounding module definitions outside the range:

- AArch64 NEON vector and aggregate tuple types such as `float64x2x4_t`, `int8x16x3_t`, `poly64x2_t`, `uint16x8_t`, and scalar polynomial types `p8`, `p16`, `p64`.
- SIMD helpers and macros: `simd_shuffle!`, `simd_extract!`, `simd_sub`, `simd_cast`, `simd_and`, `simd_ne`, `simd_lt`, `simd_select`, `transmute`, `static_assert!`, `static_assert_uimm_bits!`, and `crate::core_arch::macros::interleaving_store!`.
- NEON helper functions defined elsewhere in this file or module, including `vcombine_*`, `vget_high_*`, `vget_lane_*`, `vgetq_lane_*`, `vdup_n_*`, `vreinterpret_u8_s8`, `vqtbl*`, and `vqtbx*`.
- LLVM AArch64 intrinsics linked through local extern declarations, including `llvm.aarch64.neon.st1x*`, `llvm.aarch64.neon.st2lane.*`, `llvm.aarch64.neon.st3lane.*`, `llvm.aarch64.neon.st4lane.*`, `llvm.aarch64.neon.suqadd.*`, and `llvm.aarch64.crypto.xar`.
- Core and crate facilities: `crate::ptr::write_unaligned`, `core::ptr::write_unaligned`, `crate::mem::zeroed`, and `crate::sync::atomic::{AtomicI64, Ordering}`.

## Risks And Invariants

- These wrappers are ABI-level intrinsic definitions. Signature, target-feature, stability, and lane-const behavior must match Arm intrinsic expectations and Rust's published stdarch API.
- Pointer-casting store wrappers are intentionally low-level. Changing unaligned writes to aligned writes, or altering pointer element types, could introduce UB or change generated instructions.
- LLVM intrinsic declaration order is significant. Several store intrinsics pass vector registers first and the pointer last, matching LLVM intrinsic signatures rather than the public Rust argument order.
- Typed wrappers that forward via `transmute` rely on exact layout compatibility among signed, unsigned, and polynomial vector or pointer types. Any type layout change would affect many wrappers.
- Endian-specific shuffle masks are easy to regress. The big-endian reverse-shuffle-reverse pattern is an invariant for logical lane order parity with little-endian targets.
- `vtbx*` signed variants compare signed index vectors against positive limits after interpreting index bytes; unsigned and polynomial variants compare unsigned index vectors. This mirrors the local implementation pattern but should be checked carefully if refactored.
- Store-release intrinsics use `AtomicI64` even for `f64`, `u64`, and `p64` wrappers. This preserves the shared 64-bit release-store implementation but makes target atomic availability and pointer validity central correctness constraints.
- The chunk boundary splits both API families: it starts after `vst1_f32` and ends before the remaining `vzip2` variants, so family-level summaries require adjacent chunks.

## Unresolved Cross-Chunk References

- Previous chunk: contains `vst1_f32` and earlier `vst1` definitions, plus earlier helper/API families needed for a full generated-file ordering summary.
- Previous or earlier chunks: define or expose many helper functions used here, including `vget_high_*`, `vget_lane_*`, `vdup_n_*`, `vcombine_*`, `vqtbl*`, `vqtbx*`, and `vreinterpret_*`.
- Previous or module-level context: defines vector tuple structs and type aliases used throughout this range.
- Next chunk: continues immediately with `vzip2_u32`, the remaining `vzip2` integer/unsigned/polynomial variants, and later generated intrinsics.
- Whole-file merge should verify that all stable/unstable attributes, `target_feature` gates, and `assert_instr` expectations remain consistent across adjacent generated families, especially where this chunk only contains part of a family.


### chunk_f23e4043272b_0006 lines 31261-31526

# Chunk Research: chunk_f23e4043272b_0006

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`  
Line range: 31261-31526

## Scope Summary

This chunk is part of the generated AArch64 NEON intrinsic wrapper surface in Rust `core_arch`. It covers a consecutive group of `vzip2*` functions that expose Arm NEON "zip second half" operations for unsigned integer and polynomial vector types. Each API has separate little-endian and big-endian definitions selected by `#[cfg(target_endian = ...)]`.

The requested range begins at lines 31261-31262 with only the closing braces of the preceding `vzip2q_u16` big-endian implementation, whose declaration and body start before this chunk. The complete APIs in this chunk run from `vzip2_u32` through `vzip2q_p64`.

## APIs and Symbols

Visible complete public functions:

- `pub fn vzip2_u32(a: uint32x2_t, b: uint32x2_t) -> uint32x2_t`, with little-endian implementation at lines 31263-31275 and big-endian implementation at lines 31276-31293.
- `pub fn vzip2q_u32(a: uint32x4_t, b: uint32x4_t) -> uint32x4_t`, with little-endian implementation at lines 31294-31306 and big-endian implementation at lines 31307-31324.
- `pub fn vzip2q_u64(a: uint64x2_t, b: uint64x2_t) -> uint64x2_t`, with little-endian implementation at lines 31325-31337 and big-endian implementation at lines 31338-31355.
- `pub fn vzip2_p8(a: poly8x8_t, b: poly8x8_t) -> poly8x8_t`, with little-endian implementation at lines 31356-31368 and big-endian implementation at lines 31369-31386.
- `pub fn vzip2q_p8(a: poly8x16_t, b: poly8x16_t) -> poly8x16_t`, with little-endian implementation at lines 31387-31405 and big-endian implementation at lines 31406-31433.
- `pub fn vzip2_p16(a: poly16x4_t, b: poly16x4_t) -> poly16x4_t`, with little-endian implementation at lines 31434-31446 and big-endian implementation at lines 31447-31464.
- `pub fn vzip2q_p16(a: poly16x8_t, b: poly16x8_t) -> poly16x8_t`, with little-endian implementation at lines 31465-31477 and big-endian implementation at lines 31478-31495.
- `pub fn vzip2q_p64(a: poly64x2_t, b: poly64x2_t) -> poly64x2_t`, with little-endian implementation at lines 31496-31508 and big-endian implementation at lines 31509-31526.

Every complete function in the chunk has:

- `#[doc = "Zip vectors"]`.
- An Arm documentation link matching the function name.
- `#[inline]`.
- `#[target_feature(enable = "neon")]`.
- `#[stable(feature = "neon_intrinsics", since = "1.59.0")]`.
- `#[cfg_attr(all(test, not(target_env = "msvc"), target_endian = "little"), assert_instr(zip2))]`.

## Control Flow and Behavior

There is no data-dependent branching. The only control selection is compile-time conditional compilation:

- Little-endian targets compile the direct `simd_shuffle!` versions.
- Big-endian targets compile wrappers that reverse lane order before and after applying the same logical zip shuffle.
- The `assert_instr(zip2)` test attribute is gated to little-endian non-MSVC test builds, even on big-endian function definitions; because those definitions are not compiled on little-endian targets, this assertion effectively applies to the little-endian functions only.

The little-endian implementations select the second zipped half from concatenated vectors `a` and `b` using constant lane-index arrays:

- 2-lane 32-bit and 64-bit result forms use `[1, 3]`, producing the odd/high lane from `a` followed by the corresponding lane from `b`.
- 4-lane 32-bit and 16-bit polynomial forms use `[2, 6, 3, 7]` or equivalent lane counts, selecting the upper half of each input and interleaving by lane.
- 8-lane 8-bit and 16-bit result forms use `[4, 12, 5, 13, 6, 14, 7, 15]`.
- 16-lane 8-bit result form uses `[8, 24, 9, 25, 10, 26, 11, 27, 12, 28, 13, 29, 14, 30, 15, 31]`.

The big-endian implementations all follow the same pattern:

1. Reverse the lane order of input `a` with `simd_shuffle!(a, a, reverse_indices)`.
2. Reverse the lane order of input `b` with the same index list.
3. Compute `ret_val` using the little-endian logical `vzip2` shuffle indices.
4. Reverse `ret_val` back with the same lane-order reverse index list.

This compensates for lane ordering differences so the Rust API has the same semantic lane result across endianness.

## State and Data

The chunk contains only pure SIMD wrapper functions:

- No mutable globals.
- No local mutable state.
- No allocation, I/O, synchronization, panics, or error paths.
- The only locals are big-endian temporary bindings named `a`, `b`, and `ret_val`, each holding intermediate vector values.

The `unsafe` blocks are required to invoke `simd_shuffle!`; they do not expose caller-visible unsafe APIs because the functions themselves are safe `pub fn`s guarded by target-feature requirements.

## Dependencies

Visible dependencies and contracts include:

- AArch64 NEON support via `#[target_feature(enable = "neon")]`.
- Rust SIMD vector aliases: `uint32x2_t`, `uint32x4_t`, `uint64x2_t`, `poly8x8_t`, `poly8x16_t`, `poly16x4_t`, `poly16x8_t`, and `poly64x2_t`. Their definitions are outside this chunk.
- The compiler-provided or core-arch-provided `simd_shuffle!` macro, which must accept the vector operands and constant lane index arrays used here.
- The `assert_instr(zip2)` test helper/macro, defined elsewhere in the stdarch test infrastructure, used to verify expected instruction lowering.
- Stability and documentation attributes that bind these functions to the `neon_intrinsics` stable API since Rust 1.59.0.
- The generated-file convention in the surrounding file: identical function names are legal because exactly one endian-specific definition is compiled for a given target.

## Risks and Edge Cases

- Lane-index correctness is the main behavioral risk. These functions are tiny wrappers, so an incorrect constant index list would silently produce the wrong NEON lane ordering while still type-checking.
- The big-endian reversal pattern is easy to break if regenerated inconsistently. It depends on reversing both inputs, applying the little-endian shuffle, and reversing the result with the correct lane count for each vector type.
- Test coverage is asymmetric in this visible code: `assert_instr(zip2)` is only configured for little-endian non-MSVC test builds. Big-endian behavior relies on the generated shuffle sequence and any broader tests elsewhere.
- The duplicate public function names depend on mutually exclusive `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`. If copied without those guards, these definitions would collide.
- The APIs require the NEON target feature. Callers outside a context where NEON is available must respect Rust's target-feature calling rules.
- This chunk starts mid-function at lines 31261-31262, so a parser or reviewer considering only this chunk will see unmatched closing braces unless the previous chunk is included.

## Unresolved Cross-Chunk References

- The preceding `vzip2q_u16` big-endian implementation starts before line 31261; this chunk only includes its final two closing braces.
- The type aliases for all vector types are defined outside this line range.
- The definition and exact safety contract of `simd_shuffle!` are outside this chunk.
- The `assert_instr` macro/helper and test harness behavior are outside this chunk.
- Adjacent chunks are needed to place these wrappers in the full generated `vzip2` family, including earlier signed and unsigned variants and later functions after `vzip2q_p64`.


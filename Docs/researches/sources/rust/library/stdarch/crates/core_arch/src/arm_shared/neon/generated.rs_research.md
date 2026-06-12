# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2c85dc2058e6_0001: lines 1-7355
- chunk_e67f93e1c026_0002: lines 7356-14369
- chunk_3647f67da0ee_0003: lines 14370-21269
- chunk_59324c8b29dd_0004: lines 21270-27876
- chunk_6dd7d4ffbc5d_0005: lines 27877-35056
- chunk_9e6849cb93b7_0006: lines 35057-41931
- chunk_1c9d26528604_0007: lines 41932-49242
- chunk_f64997a2d466_0008: lines 49243-56083
- chunk_ea2e967a214b_0009: lines 56084-62392
- chunk_eae623345022_0010: lines 62393-69463
- chunk_c9341669e644_0011: lines 69464-71136

## Synthesized Findings

### chunk_2c85dc2058e6_0001 lines 1-7355

# Chunk Research: chunk_2c85dc2058e6_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 1-7355

## Scope

This chunk is the beginning of an automatically generated Rust stdarch source file for shared ARM/AArch64 NEON and related intrinsics. The header states that edits should be made in `crates/stdarch-gen-arm/spec/` and regenerated with `cargo run --bin=stdarch-gen-arm -- crates/stdarch-gen-arm/spec`.

The chunk contains:

- CRC32 intrinsic wrappers.
- ARM-only private `vpadal` helper shims.
- Public NEON arithmetic, absolute difference, absolute value, bitwise, AES, compare, and count-leading-sign-bit APIs through the start of `vcltz_f16`.
- The last visible line is the `pub fn vcltz_f16(a: float16x4_t) -> uint16x4_t {` signature; its implementation is outside this chunk.

## API Groups

### CRC32 wrappers, lines 16-202

Public functions:

- `__crc32b`, `__crc32h`, `__crc32w`: CRC32 over 8/16/32-bit input.
- `__crc32cb`, `__crc32ch`, `__crc32cw`: CRC32-C over 8/16/32-bit input.
- `__crc32d`, `__crc32cd`: ARM-only 64-bit forms implemented as two 32-bit LLVM CRC calls.

These wrappers use `#[target_feature(enable = "crc")]`, add `#[target_feature(enable = "v8")]` on ARM, and link to `llvm.aarch64.crc32*` or `llvm.arm.crc32*` via local `unsafe extern "unadjusted"` declarations. The 64-bit ARM-only functions split `u64` into low and high `u32` words and feed them sequentially to the 32-bit CRC intrinsic.

### Private ARM `vpadal` helpers, lines 204-421

Private functions:

- Signed: `priv_vpadal_s8`, `priv_vpadalq_s8`, `priv_vpadal_s16`, `priv_vpadalq_s16`, `priv_vpadal_s32`, `priv_vpadalq_s32`.
- Unsigned: `priv_vpadal_u8`, `priv_vpadalq_u8`, `priv_vpadal_u16`, `priv_vpadalq_u16`, `priv_vpadal_u32`, `priv_vpadalq_u32`.

These are `#[cfg(target_arch = "arm")]` only, require NEON and ARM v7, and wrap `llvm.arm.neon.vpadals.*` / `llvm.arm.neon.vpadalu.*` symbols. They are private helper APIs, likely consumed by later public pairwise add-and-accumulate intrinsics outside this chunk.

### Absolute difference and accumulation, lines 423-829

Public APIs include:

- `vaba_*` and `vabaq_*` for signed/unsigned 8/16/32-bit vectors.
- `vabal_*` for signed/unsigned long accumulation.
- `vabd_*`, `vabdq_*`, and `vabdl_*` families for floating, signed integer, and unsigned integer absolute differences.

Control flow is mostly compositional:

- `vaba*` computes `simd_add(a, vabd*(b, c))`.
- `vabal_s*` computes a signed absolute difference, casts through the corresponding unsigned vector width, widens, then adds to the accumulator.
- `vabal_u*` casts the unsigned absolute difference to a wider vector and adds.
- `vabd_f16`, `vabdq_f16`, `vabd_f32`, and `vabdq_f32` call LLVM float absolute-difference intrinsics.
- Integer `vabd*` wrappers call `llvm.aarch64.neon.sabd/uabd.*` or `llvm.arm.neon.vabds/vabdu.*`.
- `vabdl_s*` composes `vabd_s*`, unsigned casts, and widening casts; `vabdl_u*` casts `vabd_u*` directly.

### Absolute value and add families, lines 1432-3166

Absolute value APIs:

- `vabs_f16`, `vabsq_f16`, `vabs_f32`, `vabsq_f32` use `simd_fabs`.
- `vabs_s8`, `vabsq_s8`, `vabs_s16`, `vabsq_s16`, `vabs_s32`, `vabsq_s32` implement wrapping absolute value using `simd_neg`, `simd_ge`, and `simd_select`.
- `vabsh_f16` is a scalar `f16` wrapper implemented by duplicating into a vector, calling `vabs_f16`, and extracting lane 0.

Add APIs:

- `vadd_f16`, `vaddq_f16`, `vadd_f32`, integer `vadd_*`, and `vaddq_*` use `simd_add`.
- Polynomial `vadd_p8`, `vaddq_p8`, `vadd_p16`, `vaddq_p16`, `vadd_p64`, `vaddq_p64`, and `vaddq_p128` implement bitwise XOR semantics, not arithmetic addition.
- `vaddh_f16` uses scalar `a + b`.
- `vaddhn_*` and `vaddhn_high_*` add wide operands, shift right by half the source element width, narrow by cast, and optionally combine with a retained low vector using `vcombine_*`.
- `vaddl_*` widens both operands using `simd_cast` and adds.
- `vaddl_high_*` first extracts high lanes with `vget_high_*`, then widens and adds.
- `vaddw_*` widens the smaller operand and adds to a wider accumulator.
- `vaddw_high_*` extracts high lanes from the smaller operand, widens, and adds.

### AES crypto wrappers, lines 3168-3435

Public APIs:

- `vaesdq_u8`
- `vaeseq_u8`
- `vaesimcq_u8`
- `vaesmcq_u8`

Each API has little-endian and big-endian definitions behind mutually exclusive `#[cfg(target_endian = "...")]` gates. Little-endian forms directly call LLVM crypto intrinsics. Big-endian forms reverse byte order with `simd_shuffle!` before the LLVM call and reverse the result afterward. These require `#[target_feature(enable = "aes")]`; ARM additionally requires v8.

### Bitwise operations, lines 3437-4775

Public APIs:

- `vand*`: signed/unsigned 8/16/32/64 and 128-bit `q` variants, implemented with `simd_and`.
- `vbic*`: signed/unsigned 8/16/32/64 and `q` variants, implemented as `a & !b` using all-ones splats, `simd_xor`, and `simd_and`; unsigned variants use `transmute` for all-ones masks.
- `vbsl*`: select between `b` and `c` under mask `a`, implemented as `(a & b) | (!a & c)` with `simd_and`, `simd_xor`, `simd_or`, and `transmute`.

The `vbsl` group covers float, poly, signed, and unsigned vector shapes. Float16 variants are excluded on `arm64ec`.

### Floating absolute comparisons, lines 4777-5165

Public APIs:

- `vcage_f16`, `vcageq_f16`, `vcage_f32`, `vcageq_f32`: absolute compare greater-than-or-equal; direct LLVM calls.
- `vcagt_f16`, `vcagtq_f16`, `vcagt_f32`, `vcagtq_f32`: absolute compare greater-than; direct LLVM calls.
- `vcale_*` and `vcaleq_*`: absolute compare less-than-or-equal by swapping operands and calling `vcage*`.
- `vcalt_*` and `vcaltq_*`: absolute compare less-than by swapping operands and calling `vcagt*`.

Half-precision APIs require `neon,fp16`, are stable for non-ARM where noted, and are excluded on `arm64ec`.

### Equality comparisons, lines 5185-5545

Public APIs:

- Float: `vceq_f16`, `vceqq_f16`, `vceq_f32`, `vceqq_f32`.
- Signed integer: `vceq_s8`, `vceqq_s8`, `vceq_s16`, `vceqq_s16`, `vceq_s32`, `vceqq_s32`.
- Unsigned integer: `vceq_u8`, `vceqq_u8`, `vceq_u16`, `vceqq_u16`, `vceq_u32`, `vceqq_u32`.
- Polynomial 8-bit: `vceq_p8`, `vceqq_p8`.

All visible implementations use `simd_eq` and return unsigned mask vector types matching lane width.

### Greater-than and greater-or-equal comparisons, lines 5565-6312

Public APIs:

- `vcge_*` / `vcgeq_*` for float, signed integer, and unsigned integer vectors use `simd_ge`.
- `vcgez_f16` / `vcgezq_f16` compare half-precision vectors against explicit zero vectors built with `f16x4::new` / `f16x8::new`.
- `vcgt_*` / `vcgtq_*` for float, signed integer, and unsigned integer vectors use `simd_gt`.
- `vcgtz_f16` / `vcgtzq_f16` compare half-precision vectors against zero using `simd_gt`.

The test annotations map unsigned greater-or-equal to AArch64 `cmhs`, unsigned greater-than to `cmhi`, and signed/float forms to the expected signed/float compare mnemonics.

### Less-than and less-or-equal comparisons, lines 6333-7355

Public APIs in the fully visible part:

- `vcle_*` / `vcleq_*` for float, signed integer, and unsigned integer vectors use `simd_le`.
- `vclez_f16` / `vclezq_f16` compare half-precision vectors against explicit zero vectors using `simd_le`.
- `vclt_*` / `vcltq_*` for float, signed integer, and unsigned integer vectors use `simd_lt`.

The chunk ends at the signature for `vcltz_f16(a: float16x4_t) -> uint16x4_t`; its body and any following `vcltz*` variants are unresolved in the next chunk.

### Count leading sign bits, lines 6716-7015

Public APIs:

- Signed direct LLVM wrappers: `vcls_s8`, `vclsq_s8`, `vcls_s16`, `vclsq_s16`, `vcls_s32`, `vclsq_s32`.
- Unsigned wrappers: `vcls_u8`, `vclsq_u8`, `vcls_u16`, `vclsq_u16`, `vcls_u32`, `vclsq_u32`.

Signed variants call `llvm.arm.neon.vcls.*` or `llvm.aarch64.neon.cls.*`. Unsigned variants transmute to the corresponding signed vector and call the signed function, returning a signed vector count type.

## Control Flow Patterns

Most functions are leaf wrappers with no branching except compile-time `cfg` selection. Runtime control flow is limited to straight-line SIMD expressions:

- Direct LLVM shim call through local `unsafe extern "unadjusted"` declaration.
- Composition of previously defined NEON wrappers such as `vaba* -> vabd*`, `vabdl* -> vabd*`, `vcale* -> vcage*`, `vcalt* -> vcagt*`, and unsigned `vcls* -> signed vcls*`.
- Generic SIMD intrinsic use: `simd_add`, `simd_sub`-like operations via add/neg, `simd_cast`, `simd_and`, `simd_or`, `simd_xor`, `simd_eq`, `simd_ge`, `simd_gt`, `simd_le`, `simd_lt`, `simd_select`, `simd_fabs`, `simd_neg`, `simd_shr`, and `simd_shuffle!`.
- Lane/high-half composition with `vget_high_*`, `vcombine_*`, `vdup_n_f16`, and `vget_lane_f16`.

No mutable global state, heap allocation, loops, panics, or runtime feature detection are visible in this chunk.

## State and Type Invariants

- All APIs operate entirely on input vector/scalar values and return computed values.
- Mask-returning compare functions use unsigned vector return types with matching lane width.
- Many widening/narrowing functions rely on lane-count and element-width correspondence enforced by concrete vector types.
- `vaddhn*` narrows the high half of each lane sum by shifting before casting.
- `vbsl*` and `vbic*` depend on all-ones masks produced through signed splats and, for unsigned/poly/float forms, bit-preserving `transmute`.
- Half-precision vector APIs depend on `f16`, `f16x4`, `f16x8`, `float16x4_t`, and `float16x8_t` definitions imported from `super::*`.
- ARM/AArch64 symbol names differ behind `cfg_attr`; the Rust signature stays consistent across targets where the API is enabled.

## Dependencies

Local/imported dependencies visible through `use super::*`:

- NEON vector type aliases such as `int8x8_t`, `uint16x8_t`, `float32x4_t`, `poly8x16_t`, `p128`, and many others.
- Vector tuple/aggregate helpers used indirectly or later in the generated file are not defined here.
- SIMD helpers/macros and intrinsics such as `simd_add`, `simd_cast`, `simd_eq`, `simd_ge`, `simd_gt`, `simd_le`, `simd_lt`, `simd_select`, `simd_shuffle!`, `transmute`, `vcombine_*`, `vget_high_*`, `vdup_n_f16`, and `vget_lane_f16`.

External/compiler dependencies:

- LLVM intrinsic symbols declared in local unsafe extern blocks, including CRC, NEON absolute-difference, AES, floating absolute compare, and CLS symbols.
- Rust target feature gates: `crc`, `neon`, `fp16`, `aes`, plus ARM-specific `v7`/`v8`.
- Architecture cfgs: `target_arch = "arm"`, `aarch64`, `arm64ec`.
- Endianness cfgs for AES and some instruction assertion attributes.
- Stability/feature attributes: `neon_intrinsics`, `stdarch_neon_fp16`, `stdarch_neon_f16`, `stdarch_aarch64_crc32`, `stdarch_aarch32_crc32`, `stdarch_arm_neon_intrinsics`, and `aarch64_neon_crypto_intrinsics`.
- Test-only dependency on `stdarch_test::assert_instr`.

## Risks and Edge Cases

- This file is generated; manual edits would be overwritten and may diverge from the spec generator.
- `unsafe extern "unadjusted"` link names must exactly match LLVM backend intrinsics for every architecture and vector shape. A typo or unsupported LLVM intrinsic causes compile/link/codegen failures.
- Several public Rust names are intentionally duplicated under mutually exclusive cfgs, especially AES little-endian and big-endian versions. If cfg predicates are changed incorrectly, duplicate definitions or missing APIs can result.
- Big-endian AES byte reversal is subtle: inputs and outputs are reversed around the LLVM call. Any mismatch would produce target-endian-only crypto bugs.
- Signed absolute-value functions are explicitly wrapping. Minimum signed lane values remain negative after absolute value; this matches wrapping semantics but is a behavioral trap for consumers expecting saturation.
- Polynomial `vadd_p*` APIs implement XOR. The doc string says bitwise exclusive OR, but the function name resembles addition, so callers and reviewers must preserve polynomial semantics.
- `vbic*` and `vbsl*` rely on bitwise transmute between signed, unsigned, float, and polynomial vector representations. These casts are intentional but sensitive to vector layout/type changes.
- `vaddhn*` depends on right shifts by exact half-width constants (`8`, `16`, `32`) before narrowing; signed right shift semantics and wrapping add behavior must remain consistent with target instruction expectations.
- Half-precision APIs are excluded on `arm64ec` in this chunk for several groups. Cross-target availability must be checked when moving or reusing these wrappers.
- Compare wrappers return all-lanes mask vectors rather than booleans; downstream code must preserve mask typing and all-bits-set semantics.

## Unresolved Cross-Chunk References

- The implementation of `vcltz_f16` starts at line 7355 and continues outside this chunk. Its body, zero-vector construction, and any related `vcltzq_*` or integer `vcltz*` variants must be checked in the next chunk.
- Many helper functions/types used here are imported from `super::*` and are not defined in this chunk: vector aliases, `vcombine_*`, `vget_high_*`, lane extraction/duplication helpers, and SIMD primitive wrappers/macros.
- Private `priv_vpadal_*` helpers are defined here but not used in this visible range; likely public consumers appear later in the generated file.
- The chunk references generator inputs under `crates/stdarch-gen-arm/spec/`, but the generation rules and spec entries are outside this source chunk.
- Test expectations via `assert_instr` are visible, but actual tests or macro behavior live outside this chunk.


### chunk_e67f93e1c026_0002 lines 7356-14369

# Chunk Research: chunk_e67f93e1c026_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 7356-14369

## Scope

This chunk is a middle slice of the generated Rust `core_arch` Arm shared NEON intrinsic bindings. The file header outside this range says the file is automatically generated from `crates/stdarch-gen-arm/spec/`; this chunk should therefore be treated as generated API surface rather than hand-authored logic.

The range starts inside the body of `vcltz_f16` and continues through NEON wrappers for compare/count, combine/create, convert, dot product, duplicate, XOR, and vector extract operations. It ends mid-body in the big-endian implementation of `vext_u16`, so the final function is only partially visible in this chunk.

## APIs Defined

The chunk defines public Rust intrinsic wrappers over Arm NEON operations, with repeated variants for lane width, signedness, polynomial types, vector size, target endian, and architecture feature support.

- `vcltzq_f16` compares half-precision float lanes with zero and returns `uint16x8_t` masks. The start of the chunk also contains the tail of `vcltz_f16` from the previous chunk.
- `vclz_*` and `vclzq_*` count leading zero bits for signed and unsigned 8/16/32-bit vector lanes. Signed forms call `simd_ctlz` directly; unsigned forms reinterpret through the signed equivalents.
- `vcnt_*` and `vcntq_*` count set bits for signed, unsigned, and polynomial 8-bit lanes. Signed forms call `simd_ctpop`; unsigned and polynomial forms reinterpret through signed wrappers.
- `vcombine_*` joins two narrow vectors into one wider vector for float, signed, unsigned, and polynomial lane types. Most variants have separate little-endian and big-endian definitions under the same public name.
- `vcreate_*` constructs 64-bit-wide vector types from a `u64` by `transmute`, including float, signed, unsigned, and polynomial vector aliases. `vcreate_p64` requires `neon,aes`.
- `vcvt_*` and `vcvtq_*` convert among float16, float32, signed integers, and unsigned integers. Simple same-width conversions mostly use `simd_cast`; fixed-point scaled conversions use const generic `N` and LLVM NEON extern intrinsics.
- `vdot_*`, `vdotq_*`, `vdot_lane_*`, and `vdot_laneq_*` expose signed and unsigned dot-product vector and indexed forms under `neon,dotprod`.
- `vdup_lane_*`, `vdupq_lane_*`, `vdup_laneq_*`, and `vdupq_laneq_*` duplicate one selected lane into a scalar-width or vector-width result. Lane indices are const generic parameters with compile-time validation.
- `vdup_n_*` and `vdupq_n_*` create vectors with all lanes set to one scalar value. The chunk also defines private helper functions `vdup_n_f32_vfp4` and `vdupq_n_f32_vfp4`.
- `veor_*` and `veorq_*` expose vector bitwise XOR for signed and unsigned integer vector aliases.
- `vext_*` and `vextq_*` extract a vector from concatenated input vectors using const generic byte/lane offsets. This family begins in the chunk and continues after it.

The public functions use Rust NEON type aliases from surrounding module context, such as `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `int8x8_t`, `int8x16_t`, `uint8x8_t`, `uint8x16_t`, `poly8x8_t`, `poly16x8_t`, and related signed/unsigned 16/32/64-bit aliases.

## Control Flow

There is no complex branching in the runtime bodies. Control flow is mostly encoded at compile time through `cfg`, `cfg_attr`, target features, const generic assertions, and architecture-specific extern linkage.

Common wrapper patterns in this chunk:

- Direct SIMD operation: wrappers call compiler SIMD helpers such as `simd_lt`, `simd_ctlz`, `simd_ctpop`, `simd_cast`, `simd_xor`, or `simd_shuffle!`.
- Reinterpret delegation: unsigned or polynomial variants frequently call signed variants after `transmute`, or call `vreinterpret*` helpers before and after a lower-level intrinsic.
- Endian-specialized implementation: little-endian versions usually apply the operation directly; big-endian versions reverse input lane order with `simd_shuffle!`, perform the operation, then reverse the result.
- Const-generic immediate validation: lane or shift parameters use `static_assert!` or `static_assert_uimm_bits!` before reaching the generated instruction wrapper.
- LLVM intrinsic call: fixed-point `vcvt_n_*` wrappers and vector `vdot_*` wrappers declare `unsafe extern "unadjusted"` functions with `link_name` attributes that select either `llvm.arm.*` or `llvm.aarch64.*`.
- Degenerate extraction: `vext_s64` and `vext_u64` are unsafe public functions but only permit `N == 0` and return the first argument, matching a no-op extract.

The indexed dot-product functions compose several local APIs: they reinterpret the index vector to 32-bit lanes, duplicate the selected lane with a `vdup*` helper, reinterpret back to 8-bit lanes, then call the vector dot-product function.

## State And Data Effects

The chunk defines inline, target-feature-gated wrappers only. It has no module-level mutable state and no persistent data structures.

Observable effects are through values returned by SIMD operations:

- Comparison and count wrappers return lane-wise masks or counts.
- Combine/create/duplicate/extract wrappers rearrange lane data without accessing memory.
- Conversion wrappers return numerically converted vectors; scaled fixed-point conversions use `N` as the immediate number of fractional bits.
- Dot-product wrappers accumulate products into the `a` accumulator operand and return the resulting vector.
- XOR wrappers return bitwise-exclusive-or results.

The primary "state" carried by the chunk is type- and target-level API metadata: `#[target_feature]`, `#[stable]`/`#[unstable]`, `#[cfg(not(target_arch = "arm64ec"))]`, `#[rustc_legacy_const_generics]`, and test-only `assert_instr` expectations. These attributes determine whether a wrapper exists, what CPU feature must be enabled to call it, what stability gate applies, and what machine instruction tests should assert.

## Dependencies

- The chunk relies on `use super::*` from the file prelude for NEON vector type aliases, polynomial scalar aliases (`p8`, `p16`), `f16`, vector constructors such as `f16x4::new`, reinterpret helpers such as `vreinterpret_s32_s8`, and macros/helpers including `static_assert!`, `static_assert_uimm_bits!`, and `simd_shuffle!`.
- It depends on Rust compiler SIMD intrinsics/macros visible from the surrounding `core_arch` implementation, including `simd_lt`, `simd_ctlz`, `simd_ctpop`, `simd_cast`, `simd_xor`, and `transmute`.
- LLVM backend intrinsic names are hard-coded in fixed-point conversion and dot-product wrappers, for example `llvm.arm.neon.vcvtfxs2fp.*`, `llvm.aarch64.neon.vcvtfp2fxu.*`, `llvm.arm.neon.sdot.*`, and `llvm.aarch64.neon.udot.*`.
- Target configuration drives API availability: `target_arch = "arm"` often adds `v7`, `v8`, `fp16`, or `vfp4`; non-Arm 32-bit targets use AArch64/Arm64EC intrinsic names; several float16 APIs are excluded on `arm64ec`.
- Test builds depend on `stdarch_test::assert_instr` imported near the file start to verify expected assembly mnemonics such as `clz`, `cnt`, `vcvt`, `scvtf`, `fcvtzs`, `sdot`, `udot`, `dup`, `eor`, and `ext`.

## Risks And Invariants

- Generated-file invariant: manual edits to this chunk risk divergence from the Arm intrinsic spec generator. Behavioral changes should be made in the generator specification and regenerated.
- ABI and LLVM-linkage risk: extern declarations use `unsafe extern "unadjusted"` with exact vector signatures and `link_name` strings. A wrong signature, architecture gate, or intrinsic name would compile incorrectly or fail during codegen.
- Endian correctness is subtle. Many functions intentionally define duplicate public names behind mutually exclusive `#[cfg(target_endian = "...")]`; the big-endian paths reverse lanes before and after the core operation. Missing one reversal would produce valid-looking but lane-swapped results.
- Const generic bounds are part of the safety contract for immediate instructions. `static_assert_uimm_bits!(LANE, bits)` and `static_assert!(N >= ... && N <= ...)` prevent invalid instruction immediates from reaching backend intrinsics.
- Several safe public functions contain internal `unsafe` blocks. Soundness depends on vector type layout compatibility for `transmute`, valid SIMD shuffle indices, and correct target-feature gating.
- `vext_s64` and `vext_u64` are public `unsafe fn` even though their implementation is a no-op. Their safety docs are generic "Neon intrinsic unsafe"; callers still must satisfy target-feature requirements.
- Stability attributes differ by architecture and feature family. Non-Arm NEON APIs are often stable since `1.59.0`, float16 APIs are stable under `stdarch_neon_fp16` since `1.94.0`, dot-product APIs remain unstable under `stdarch_neon_dotprod`, and Arm 32-bit NEON APIs are gated by `stdarch_arm_neon_intrinsics`.

## Unresolved Cross-Chunk References

- Lines before 7356 contain the doc attributes, feature gates, and function signature for `vcltz_f16`; this chunk starts at its final `simd_lt` body expression.
- File-level imports, the generated-file warning, type definitions, macro definitions, and helper implementations are outside this chunk. This report infers them from visible use sites and the file prelude.
- The complete `vext_u16` big-endian body is not fully inside the requested range. Lines after 14369 finish the `simd_shuffle!` call, reverse the result, close the function, and continue with further `vext` variants such as `vextq_u32`.
- Additional NEON intrinsic families before and after this range are needed for a complete per-file API inventory. This chunk should not be treated as the final merged report for `generated.rs`.


### chunk_3647f67da0ee_0003 lines 14370-21269

# Chunk Research: chunk_3647f67da0ee_0003

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 14370-21269

## Scope

This chunk covers the latter part of the generated shared ARM NEON intrinsic table. It starts inside the big-endian implementation of `vext_u16` from the previous chunk, then includes complete families for vector extract, fused multiply-add/subtract, lane/high/low extraction, halving add/subtract, and a large portion of the unsafe `vld1*` load APIs. It ends inside the `vld1q_p8_x4` implementation, immediately before the `vld1_p16_x2` family continues in the next chunk.

## Public API Surface

- `vext*` extract intrinsics:
  - Visible tail of `vext_u16` big-endian implementation from the previous chunk.
  - Complete little/big-endian pairs for `vextq_u32`, `vext_p16`, `vextq_s64`, `vextq_u64`, `vextq_s8`, `vextq_u8`, and `vextq_p8`.
  - These are const-generic APIs using `#[rustc_legacy_const_generics(2)]` and immediate bounds via `static_assert_uimm_bits!`.

- Floating fused multiply-add/subtract:
  - `vfma_f16`, `vfmaq_f16`, `vfma_f32`, `vfmaq_f32`.
  - Scalar-broadcast variants `vfma_n_f32`, `vfmaq_n_f32`.
  - Subtract variants `vfms_f16`, `vfmsq_f16`, `vfms_f32`, `vfmsq_f32`, `vfms_n_f32`, `vfmsq_n_f32`.
  - FP16 forms require `neon,fp16`, are gated away from `arm64ec`, and use the newer FP16 stabilization/unstable attributes visible in this generated file.

- Vector high/low extraction:
  - `vget_high_*` and `vget_low_*` for `f16`, `f32`, `p8`, `p16`, `p64`, signed integer, and unsigned integer vector types.
  - Most definitions are split into `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]` versions.
  - 64-bit one-lane return forms construct `*_x1_t` wrappers or use `transmute(u64x1::new(...))` for polynomial vectors.

- Lane-to-scalar extraction:
  - `vget_lane_*` and `vgetq_lane_*` for float, polynomial, signed, and unsigned lanes.
  - Uses const-generic lane indexes, usually checked by `static_assert_uimm_bits!`; single-lane 64-bit forms use `static_assert!(IMM5 == 0)`.
  - Big-endian versions reverse vector lane order before `simd_extract!`.

- Halving arithmetic:
  - `vhadd_*`/`vhaddq_*` for signed and unsigned 8/16/32-bit lanes.
  - `vhsub_*`/`vhsubq_*` for signed and unsigned 8/16/32-bit lanes.
  - These wrappers declare target-specific LLVM intrinsics inside each function with `unsafe extern "unadjusted"` and call the local private symbol immediately.

- Unsafe load intrinsics:
  - Duplication loads `vld1_dup_*` and `vld1q_dup_*` for FP, polynomial, signed, and unsigned scalar element types.
  - Plain ARM-only single-register loads `vld1_*` and `vld1q_*` for `f16`, `f32`, integer, and polynomial vectors.
  - Lane loads `vld1_lane_*` and `vld1q_lane_*` insert one loaded scalar into an existing vector.
  - Multi-register load families `_x2`, `_x3`, `_x4` are present for `f16`, `f32`, `p64`, signed, unsigned, and the beginning of `p8`; these mostly use `crate::ptr::read_unaligned(a.cast())`.

## Control Flow and Implementation Patterns

- The generated code is a flat sequence of independent `#[inline]` intrinsic functions. There is no shared runtime dispatch, no loops, and no persistent state.
- Endianness is handled statically with duplicated definitions under `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`. Big-endian bodies typically:
  - Reverse the input vector with `simd_shuffle!`.
  - Perform the logical extract/select/insert operation.
  - Reverse the result where a vector is returned.
- `vext*` functions concatenate two vector operands using `simd_shuffle!(a, b, [...])`; the const generic offset is bounded to the log2 lane count.
- FMA functions call `simd_fma(b, c, a)`, matching accumulator semantics `a + b * c`. Scalar `_n_f32` variants first create vector splats via `vdup_n_f32_vfp4` or `vdupq_n_f32_vfp4`.
- FMS functions implement subtract by negating `b` with `simd_neg` and reusing the corresponding FMA wrapper.
- Lane extraction is a direct `simd_extract!` after compile-time lane validation.
- Lane loads are direct `simd_insert!(src, lane, *ptr)`, so the raw pointer dereference is the unsafe operation.
- ARM-only single-register loads call lower-level `vld1_*` LLVM wrappers with alignment constants derived from `crate::mem::align_of::<T>()`.
- Multi-register structure loads use unaligned typed reads of tuple/vector aggregate types. The pointer is cast to the aggregate return type and read with `crate::ptr::read_unaligned`.

## State and Data Dependencies

- No global mutable state is read or written.
- Compile-time state comes from `cfg` attributes:
  - `target_arch` selects ARM vs AArch64/ARM64EC code paths and stability attributes.
  - `target_endian` selects lane-order compensation.
  - target features include `neon`, `v7`, `v8`, `vfp4`, `fp16`, and `aes` depending on the intrinsic.
- Type dependencies include NEON vector aliases such as `int8x16_t`, `uint32x4_t`, `poly64x1_t`, `float16x8_t`, aggregate load types such as `uint64x2x4_t`, and scalar polynomial aliases `p8`, `p16`, `p64`.
- Intrinsic dependencies include `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `simd_fma`, `simd_neg`, `transmute`, splat constructors such as `i16x8::splat`, and target-specific LLVM bindings declared inline for halving arithmetic and some ARM loads.
- Several functions call neighboring public intrinsics in this same generated file, including `vfma_*`, `vfmaq_*`, `vfms_*`, `vld1_lane_f16`, `vld1q_lane_f16`, and arch-specific `crate::core_arch::{arm,aarch64}::vld1_*` wrappers.

## Safety and Risk Notes

- All `vld1*` APIs in this chunk are `unsafe` because callers must supply valid pointers to enough initialized memory for the requested element or aggregate load.
- Duplication loads dereference `*ptr`; misaligned pointers can still be UB at the Rust dereference level unless the implementation routes through an unaligned read. The multi-register `_xN` forms explicitly use `read_unaligned`, but many scalar duplication/lane forms do not.
- `_x2`, `_x3`, and `_x4` structure loads depend on the memory layout of aggregate NEON tuple types matching the architecture intrinsic ABI. This is generated code, but it is a key cross-type contract.
- Big-endian shuffle masks are easy to regress because the logical lane index must remain stable while physical vector order is reversed. The visible pattern is consistent in this chunk.
- Const generic lane and offset bounds are compile-time guarded. For one-lane 64-bit forms, `static_assert!(LANE == 0)`/`static_assert!(IMM5 == 0)` prevents invalid insertion/extraction.
- FP16 functions have extra cfg exclusions for `arm64ec` and unstable feature gates. Any refactor must preserve these gates to avoid exposing unsupported ABI or instruction combinations.
- Halving arithmetic depends on exact LLVM intrinsic names differing by architecture, signedness, lane width, and vector width. Link-name mistakes would usually compile-fail or produce wrong instruction selection.

## Unresolved Cross-Chunk References

- The chunk begins after the signature and most attributes for the big-endian `vext_u16` implementation. The source of that function is in the previous chunk; only its final shuffle and closing braces are visible here.
- The chunk ends before `vld1_p16_x2` and subsequent polynomial 16-bit multi-load functions, which continue in the next chunk.
- Type aliases, SIMD macro definitions, `static_assert*` macros, `transmute`, splat vector constructors, and low-level LLVM intrinsic declarations are defined elsewhere in `core_arch` or earlier in the file.
- ARM/AArch64 arch-specific wrappers referenced by `crate::core_arch::arm::vld1_*` and `crate::core_arch::aarch64::vld1_*` are outside this chunk.


### chunk_59324c8b29dd_0004 lines 21270-27876

# Chunk Research: chunk_59324c8b29dd_0004

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 21270-27876

## Scope

This chunk is a generated ARM/AArch64 NEON intrinsic block. It starts in the tail of the `vld1_*` load family, covers most of the `vld2_*`, `vld3_*`, and `vld4_*` load families, includes `vldrq_p128`, and begins the `vmax_*` vector maximum family. The chunk ends before the full `vmax_u32` body is visible, so that item is a cross-chunk continuation.

## APIs Covered

- `vld1_p16_x2`, `vld1_p16_x3`, `vld1_p16_x4`, `vld1q_p16_x2`, `vld1q_p16_x3`, and `vld1q_p16_x4` load multiple single-element polynomial-16 structures into tuple vector return types with `crate::ptr::read_unaligned(a.cast())`.
- Private ARM-only `vld1_*` helper wrappers expose LLVM `llvm.arm.neon.vld1.*` intrinsics for integer, float32, and float16 vectors, with an alignment const generic or explicit alignment parameter.
- `vld1q_dup_p64` loads one polynomial 64-bit lane via `vld1q_lane_p64::<0>` and duplicates it with `simd_shuffle!(x, x, [0, 0])`.
- `vld2_dup_*`, `vld2q_dup_*`, `vld2_*`, `vld2q_*`, `vld2_lane_*`, and `vld2q_lane_*` expose two-register deinterleaving, duplicate, and lane-load forms for `f16`, `f32`, signed integers, unsigned integers, and polynomial types.
- `vld3_dup_*`, `vld3q_dup_*`, `vld3_*`, `vld3q_*`, `vld3_lane_*`, and `vld3q_lane_*` repeat the same pattern for three-register tuple return types.
- `vld4_dup_*`, `vld4q_dup_*`, `vld4_*`, `vld4q_*`, `vld4_lane_*`, and `vld4q_lane_*` repeat the pattern for four-register tuple return types.
- `vldrq_p128` loads a `p128` directly from `*const p128` with `*a`.
- `vmax_f16`, `vmaxq_f16`, `vmax_f32`, and `vmaxq_f32` call target-specific LLVM floating maximum intrinsics.
- `vmax_s8`, `vmaxq_s8`, `vmax_s16`, `vmaxq_s16`, `vmax_s32`, `vmaxq_s32`, `vmax_u8`, `vmaxq_u8`, `vmax_u16`, and `vmaxq_u16` implement integer maxima using `simd_ge` masks and `simd_select`.

## Control Flow and Implementation Patterns

The chunk has no dynamic branching beyond SIMD selection. Each public intrinsic is a thin wrapper with target attributes, optional compile-time immediate validation, and one direct implementation expression.

Load wrappers use several recurring strategies:

- Direct unaligned aggregate reads for tuple-like loads where the Rust representation can be read from memory (`vld1_p16_x*`, some 64-bit tuple loads on non-ARM).
- Direct LLVM intrinsic calls through `unsafe extern "unadjusted"` blocks for ARM-specific or AArch64-specific lowering. ARM forms generally pass `*const i8` plus an element-size immediate; AArch64 forms usually pass typed pointers and encode the lane as `i64`.
- `crate::core_arch::macros::deinterleaving_load!` on non-ARM for several `vld3*` and `vld4*` normal loads, giving the macro responsibility for deinterleaving memory into tuple vector registers.
- Type forwarding by `transmute`, where unsigned and polynomial APIs reuse signed implementations with identical bit layouts.
- Lane wrappers validate `LANE` using `static_assert_uimm_bits!` before passing lane immediates to LLVM or to the signed implementation they wrap.

The `vmax_*` wrappers use two patterns. Floating-point maxima call LLVM intrinsics (`llvm.arm.neon.vmaxs.*` or `llvm.aarch64.neon.fmax.*`) to preserve architecture floating semantics. Integer maxima avoid explicit LLVM declarations and compute a comparison mask with `simd_ge`, then select either `a` or `b`.

## State and Safety

There is no persistent runtime state. State exists only in input pointers, vector tuple arguments, compile-time const generic lane indices, and target-feature/cfg metadata.

Most load APIs are `pub unsafe fn` because callers must provide valid readable memory for the exact structure size implied by the intrinsic. Some implementations use unaligned reads, but that does not remove requirements that the pointer be non-null, dereferenceable, and valid for the full aggregate. `vldrq_p128` uses `*a`, not `read_unaligned`, so alignment requirements for `p128` are especially visible in this chunk.

Lane-load APIs preserve prior vector tuple state through parameter `b`, replacing only the requested lane across the tuple registers. Incorrect lane constants are rejected at compile time by `static_assert_uimm_bits!` where the function body is visible.

Target-feature gating is part of the safety contract. Most APIs require `neon`; ARM forms often also require `v7` or `v8`; polynomial 64-bit paths use `neon,aes`; float16 paths use `fp16` and are marked under `stdarch_neon_f16` or `stdarch_neon_fp16`, with `cfg(not(target_arch = "arm64ec"))` exclusions on several f16 APIs.

## Dependencies

- Vector and tuple aliases such as `float16x4x2_t`, `int8x16x4_t`, `poly16x8x3_t`, and related scalar polynomial aliases (`p8`, `p16`, `p64`, `p128`) are defined outside this chunk.
- Compiler/standard intrinsics and helpers: `simd_ge`, `simd_select`, `simd_shuffle!`, `transmute`, `u64x2::splat`, and `crate::ptr::read_unaligned`.
- Generated macro dependency: `crate::core_arch::macros::deinterleaving_load!`.
- Compile-time validation macro: `static_assert_uimm_bits!`.
- LLVM intrinsic symbols referenced by `link_name`, including `llvm.arm.neon.vld*`, `llvm.aarch64.neon.ld*r`, `llvm.aarch64.neon.ld*lane`, and `llvm.*.neon.fmax/vmaxs`.
- Attribute/test infrastructure: `#[target_feature]`, `#[cfg_attr(..., assert_instr(...))]`, stability attributes, and `#[rustc_legacy_const_generics]`.

## Risks and Edge Cases

- The generated ARM and non-ARM definitions intentionally reuse the same Rust API names behind mutually exclusive `cfg` gates. Any cfg mistake can create duplicate definitions or missing APIs for a target.
- The ARM LLVM wrappers pass element-size immediates such as `1`, `2`, `4`, or `8`; a generator error in those constants would silently change load interpretation.
- Many unsigned and polynomial wrappers are pure bit reinterpretations of signed implementations. That is efficient but depends on exact ABI/layout compatibility of all tuple vector aliases.
- `vldrq_p128` performs a direct dereference. Unlike many neighboring load helpers, this can be alignment-sensitive and is more obviously UB for invalid or misaligned input.
- AArch64 lane wrappers use `i64` lane immediates while ARM wrappers use `i32`; generator consistency matters for LLVM signature matching.
- Some f16 APIs are unstable and excluded for `arm64ec`; cross-target API availability is intentionally uneven and should be checked with target-specific tests.
- The integer `vmax_*` implementation uses `a >= b` followed by select. This preserves a deterministic tie choice of `a`; any future rewrite to a different intrinsic must preserve observable semantics where relevant.

## Unresolved Cross-Chunk References

- The chunk begins mid-`vld1` section; preceding docs and earlier `vld1_*` APIs are outside this range.
- `vld1q_lane_p64`, used by `vld1q_dup_p64`, is defined outside this chunk.
- Type aliases, tuple struct field definitions, and helper macros/intrinsics are external to this chunk.
- The `vmax_u32` item starts at the end of the range but its full attributes/body continue in the next chunk.
- The full generated-family context for adjacent `vld1`, subsequent `vmax`, and later arithmetic/compare intrinsics must be resolved in neighboring chunk reports before producing a merged per-file report.


### chunk_6dd7d4ffbc5d_0005 lines 27877-35056

# Chunk Research: chunk_6dd7d4ffbc5d_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 27877-35056

## Scope

This chunk is a generated Rust `core_arch` NEON intrinsic wrapper slice. It starts inside the attribute block for `vmax_u32` and then contains a continuous run of public wrappers through the beginning of `vpadalq_s32`. The range is not syntactically independent: the first function's full metadata begins before line 27877, and the final function's aarch64/arm64ec branch continues after line 35056.

The visible code is mostly thin, inline, target-feature-gated wrappers around portable SIMD operations, lane-duplication helpers, widening/narrowing casts, LLVM intrinsic extern declarations, and a few architecture-specific private helper calls.

## APIs Defined

This chunk defines 321 `pub fn` NEON APIs. The visible families are:

- `vmax_u32` and `vmaxq_u32`: unsigned vector max for 2-lane and 4-lane `u32`, implemented with `simd_ge` plus `simd_select`.
- `vmaxnm_*`, `vmin_*`, and `vminnm_*`: floating max-number/min/min-number wrappers for `f16` and `f32`, plus integer min wrappers for signed and unsigned 8/16/32-bit lanes.
- `vmla*`, `vmlal*`, `vmls*`, and `vmlsl*`: multiply-accumulate and multiply-subtract families, including vector, scalar `_n`, lane, laneq, widening-long, and widening-long subtract variants.
- `vmmlaq_s32` and `vmmlaq_u32`: unstable i8 matrix multiply-accumulate wrappers requiring `neon,i8mm`, lowered through architecture-specific LLVM intrinsic names.
- `vmov_n_*` and `vmovq_n_*`: duplicate scalar-to-vector aliases that delegate to the corresponding `vdup_n_*` or `vdupq_n_*` helpers.
- `vmovl_*` and `vmovn_*`: widening and narrowing integer moves implemented with `simd_cast`.
- `vmul*` and `vmull*`: vector, scalar, lane, laneq, polynomial, and widening multiply wrappers.
- `vmvn*`, `vneg*`, `vorn*`, and `vorr*`: bitwise-not, arithmetic negate, OR-not, and OR wrappers.
- `vpadal_s8`, `vpadalq_s8`, `vpadal_s16`, `vpadalq_s16`, `vpadal_s32`, and the partial `vpadalq_s32`: signed pairwise add-and-accumulate long wrappers.

All functions expose Arm C intrinsic names as Rust functions over vector typedefs such as `uint32x4_t`, `float16x8_t`, `int16x4_t`, `poly8x16_t`, and related scalar types (`f16`, `f32`, `i16`, `u32`, etc.).

## Control Flow

Most functions are straight-line expression wrappers:

- Comparison/select wrappers compute a mask with `simd_ge` or `simd_le`, then select either input vector with `simd_select`.
- Arithmetic wrappers use `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, and `simd_cast` directly.
- Scalar `_n` wrappers first duplicate a scalar with `vdup_n_*` or `vdupq_n_*`, then call the vector form.
- Lane and laneq wrappers validate `LANE` with `static_assert_uimm_bits!`, duplicate the selected lane with `vdup_lane_*`, `vdup_laneq_*`, `vdupq_lane_*`, or `vdupq_laneq_*`, then call the vector form.
- Long accumulate/subtract wrappers compose widening multiply helpers such as `vmull_s16`, `vmull_u32`, or lane versions with `simd_add`/`simd_sub`.
- Some floating min/max-number, polynomial multiply, and i8 matrix multiply APIs declare an `unsafe extern "unadjusted"` function inside the wrapper and immediately call it.
- `vpadal*` wrappers branch at compile time: on `target_arch = "arm"` they call `priv_vpadal*` helpers; on `aarch64`/`arm64ec` they compute `simd_add(vpaddl*(b), a)`.

There is no runtime branching except through code produced by the compiler for the SIMD operations. The visible `#[cfg]` blocks are compile-time architecture selection.

## State And Side Effects

The wrappers do not mutate Rust-visible global state. Their only effects are returning SIMD vector values derived from their arguments.

Important state-like contracts are encoded in attributes:

- `#[target_feature(enable = "neon")]` is common, with additional `fp16`, `i8mm`, `v7`, `v8`, or `fp-armv8` gating where required.
- `#[cfg_attr(..., stable(...))]` and `#[unstable(...)]` expose stability state. Non-ARM targets generally have stable `neon_intrinsics` since `1.59.0`; fp16 functions use newer feature gates such as `stdarch_neon_fp16` or `stdarch_neon_f16`; i8mm matrix multiply remains unstable.
- `#[cfg(not(target_arch = "arm64ec"))]` excludes several fp16 APIs from arm64ec even though some link-name attributes mention arm64ec in shared patterns.
- Test-only `assert_instr` attributes encode expected instruction selection for ARM, AArch64, and arm64ec.

Arithmetic behavior follows the underlying SIMD operations. Integer multiply/add/subtract wrappers appear to use wrapping lane arithmetic as provided by Rust SIMD intrinsics. Floating wrappers inherit IEEE/LLVM behavior for the selected intrinsic, especially for `fmaxnm`/`fminnm` NaN handling.

## Dependencies

Visible code depends on definitions and helpers elsewhere in `generated.rs` or imported by the surrounding module:

- Vector aliases and scalar element types: `int8x8_t`, `int16x4_t`, `int32x4_t`, `int64x2_t`, `uint8x16_t`, `uint16x8_t`, `uint32x4_t`, `uint64x2_t`, `float16x4_t`, `float32x4_t`, `poly8x16_t`, `poly16x8_t`, `f16`, `p8`, and `p16`.
- Core SIMD intrinsics: `simd_ge`, `simd_le`, `simd_select`, `simd_add`, `simd_sub`, `simd_mul`, `simd_cast`, `simd_neg`, `simd_xor`, and `simd_or`.
- Lane and scalar duplication helpers: `vdup_n_*`, `vdupq_n_*`, `vdup_lane_*`, `vdup_laneq_*`, `vdupq_lane_*`, and `vdupq_laneq_*`.
- Widening and pairwise helpers reused compositionally: `vmull_*`, `vmull_lane*`, `vmull_laneq*`, `vpaddl_*`, and `vpaddlq_*`.
- ARM-only private helpers for pairwise add-accumulate long: `priv_vpadal_s8`, `priv_vpadalq_s8`, `priv_vpadal_s16`, `priv_vpadalq_s16`, `priv_vpadal_s32`, and `priv_vpadalq_s32`.
- Macros and attributes supplied by the stdarch build/test environment: `static_assert_uimm_bits!`, `assert_instr`, `rustc_legacy_const_generics`, `target_feature`, `cfg_attr`, `stable`, and `unstable`.
- LLVM intrinsic symbols referenced by `link_name`, including `llvm.arm.neon.vmaxnm.*`, `llvm.aarch64.neon.fmaxnm.*`, `llvm.arm.neon.vminnm.*`, `llvm.aarch64.neon.fminnm.*`, `llvm.aarch64.neon.pmull.v8i16`, `llvm.arm.neon.vmullp.v8i16`, `llvm.aarch64.neon.smmla.v4i32.v16i8`, and `llvm.aarch64.neon.ummla.v4i32.v16i8`.

## Risks And Invariants

- The chunk is generated code. Manual edits are risky because name, type, target-feature, stability, doc URL, and expected-instruction metadata must stay synchronized across many near-identical overloads.
- Lane wrappers rely on `static_assert_uimm_bits!` with widths matching source vector lane counts. A wrong width would either reject valid lanes or allow invalid lane immediates that cannot lower to the intended instruction.
- The wrappers often compose operations instead of calling a single target intrinsic. Instruction selection tests are therefore important; harmless-looking rewrites could regress codegen from a single NEON instruction to a longer sequence.
- `unsafe extern "unadjusted"` declarations must match LLVM intrinsic ABI, lane count, and element type exactly. A mismatched vector type or link name would be a compile-time or backend-lowering hazard.
- The fp16 APIs have extra architecture exclusions and feature gates. Removing `cfg(not(target_arch = "arm64ec"))` or changing `target_feature(enable = "neon,fp16")` would alter the public surface and may expose unsupported lowering.
- `vorn_u*`/`vornq_u*` use `transmute(c)` to construct an all-ones mask of the right unsigned vector shape before `simd_xor`. This depends on vector layout equivalence and on `c` being imported/defined as the local all-ones vector constant outside this chunk.
- `vpadal*` uses different lowering strategies for ARM and AArch64/arm64ec. The two branches must remain semantically equivalent even though one uses private helper intrinsics and the other composes `vpaddl*` with `simd_add`.
- The source range ends before `vpadalq_s32` is closed, so any parser or merger must combine the next chunk before compiling or reasoning about balanced braces.

## Unresolved Cross-Chunk References

- Lines before 27877 contain the missing leading attributes and documentation for `vmax_u32`.
- Definitions of vector types, imported SIMD intrinsics, `c` all-ones constants, macros, and private helper functions are outside this chunk.
- Many wrappers call helper APIs generated earlier or later in the same file, especially `vdup*`, `vmull*`, and `vpaddl*`.
- The full body and closing braces for `vpadalq_s32` continue after line 35056, and subsequent unsigned `vpadal*` APIs are likely in the next chunk.
- The generation source or template that created this repetitive wrapper sequence is not visible here; validating broad edits requires checking that generator and the stdarch NEON tests outside this range.


### chunk_9e6849cb93b7_0006 lines 35057-41931

# Chunk Research: chunk_9e6849cb93b7_0006

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 35057-41931

## Scope

This chunk is a generated block of Arm NEON intrinsic wrappers. It begins in the tail of the unsigned pairwise add-and-accumulate-long family and continues through pairwise add/long-add/max/min, saturating absolute/add/multiply/narrow/negate/shift/subtract, rounding add-high-narrow, and the start of reciprocal-estimate wrappers. The visible code is almost entirely public `pub fn` intrinsic APIs with architecture, endian, feature-stability, and instruction-assertion attributes.

The chunk is partial: it starts immediately after signed `vpadal*` code from the prior chunk and ends just after `vrecpeq_f32`, before the unsigned reciprocal-estimate family visible in the next chunk.

## Public API Families

- `vpadal_u8`, `vpadalq_u8`, `vpadal_u16`, `vpadalq_u16`, `vpadal_u32`, `vpadalq_u32`: unsigned pairwise long add and accumulate wrappers. On `arm`, they delegate to private `priv_vpadal*` helpers defined outside this chunk. On `aarch64`/`arm64ec`, they compose `vpaddl*` plus `simd_add`.
- `vpadd_f16`, `vpadd_f32`, `vpadd_s8`, `vpadd_s16`, `vpadd_s32`, `vpadd_u8`, `vpadd_u16`, `vpadd_u32`: pairwise add wrappers. Floating and signed integer variants call LLVM `vpadd`/`faddp`/`addp` intrinsics directly, with duplicated little-endian and big-endian definitions. Unsigned integer variants reuse signed implementations through `transmute`.
- `vpaddl_s8`, `vpaddlq_s8`, `vpaddl_s16`, `vpaddlq_s16`, `vpaddl_s32`, `vpaddlq_s32`, and unsigned equivalents: pairwise add-long wrappers mapped to signed/unsigned LLVM `saddlp`/`uaddlp` or Arm `vpaddls`/`vpaddlu` intrinsics.
- `vpmax_*` and `vpmin_*` for `f32`, signed integer, and unsigned integer vector widths: pairwise max/min wrappers with direct LLVM intrinsic calls and endian-specific shuffle correction.
- `vqabs_s8`, `vqabsq_s8`, `vqabs_s16`, `vqabsq_s16`, `vqabs_s32`, `vqabsq_s32`: signed saturating absolute value, mapped to `sqabs`/`vqabs`.
- `vqadd_*` and `vqaddq_*` for signed and unsigned 8/16/32/64-bit vectors: saturating add wrappers implemented through `simd_saturating_add`.
- `vqdmlal_*` and `vqdmlsl_*`: widening saturating doubling multiply-accumulate/subtract-long wrappers. Lane and scalar variants validate const indices or duplicate scalars, then compose base `vqdmull*` results with `vqaddq_*` or `vqsubq_*`.
- `vqdmulh_*`, `vqdmulhq_*`, `vqdmull_*`: saturating doubling multiply-high and multiply-long wrappers. Base vector forms call LLVM `sqdmulh`/`sqdmull` intrinsics; lane and scalar forms extract or duplicate a scalar and call the base forms.
- `vqmovn_*`, `vqmovun_*`: saturating narrowing conversion wrappers, including signed-to-signed, unsigned-to-unsigned, and signed-to-unsigned variants mapped to `sqxtn`, `uqxtn`, and `sqxtun`.
- `vqneg_*`, `vqnegq_*`: signed saturating negate wrappers mapped to `sqneg`/`vqneg`.
- `vqrdmulh_*`, `vqrdmulhq_*`: rounding saturating doubling multiply-high wrappers and scalar/lane convenience forms. Base forms call LLVM `sqrdmulh`; wrappers duplicate lane/scalar operands.
- `vqrshl_*`, `vqrshlq_*`: signed and unsigned saturating rounding variable shift-left wrappers. Signed versions take signed shift-count vectors; unsigned versions take unsigned data and signed shift-count vectors.
- `vqrshrn_n_*`, `vqrshrun_n_*`: saturating rounding shift-right-and-narrow fixed-shift wrappers. Each exists in separate `target_arch = "arm"` and `not(target_arch = "arm")` definitions with different LLVM intrinsic signatures.
- `vqshl_n_*`, `vqshlq_n_*`: saturating fixed left-shift wrappers for signed and unsigned vectors. These validate shift immediates with `static_assert_uimm_bits!`, create signed shift-count vectors with `vdup*_s*`, then call variable-shift `vqshl*`.
- `vqshl_*`, `vqshlq_*`: variable saturating shift-left wrappers for signed and unsigned data. Base forms call LLVM `sqshl`/`uqshl` or Arm `vqshifts`/`vqshiftu`.
- `vqshlu_n_*`, `vqshluq_n_*`: signed saturating shift-left producing unsigned vectors. Arm and non-Arm definitions are separate; both pass a constant positive shift vector to LLVM `vqshiftsu`/`sqshlu`.
- `vqshrn_n_*`, `vqshrun_n_*`: non-rounding saturating shift-right-and-narrow fixed-shift wrappers, again split between Arm vector-shift-operand intrinsics and non-Arm immediate-operand intrinsics.
- `vqsub_*`, `vqsubq_*`: saturating subtract wrappers for signed and unsigned 8/16/32/64-bit vectors, implemented through `simd_saturating_sub`.
- `vraddhn_high_*`, `vraddhn_*`: rounding add returning high narrow. High-half forms compute low/narrow result via `vraddhn_*` and combine with an existing low half via `vcombine_*`; unsigned forms reuse signed `vraddhn_s*` with `transmute`.
- `vrecpe_f16`, `vrecpeq_f16`, `vrecpe_f32`, `vrecpeq_f32`: reciprocal-estimate wrappers for half and single precision floating vectors. The half-precision APIs require `neon,fp16` and exclude `arm64ec`.

## Control Flow and Implementation Patterns

Most functions are single-expression wrappers with no data-dependent branching. The meaningful control flow is compile-time selection through `#[cfg]` and `#[cfg_attr]`:

- Architecture split: many wrappers select `target_arch = "arm"` behavior separately from `aarch64`/`arm64ec` behavior. Arm often uses legacy LLVM Arm NEON intrinsic names and `target_feature(enable = "v7")`; AArch64 uses AArch64 intrinsic names and stable `neon_intrinsics` attributes.
- Endian split: `vpadd_*`, `vpmax_*`, and `vpmin_*` signed/floating/integer wrappers have separate little-endian and big-endian definitions. Little-endian variants call LLVM directly. Big-endian variants reverse vector lane order with `simd_shuffle!`, call the same LLVM intrinsic, then reverse the result back.
- Fixed shift split: `vqrshrn_n_*`, `vqrshrun_n_*`, `vqshlu_n_*`, `vqshrn_n_*`, and `vqshrun_n_*` have duplicate public names under mutually exclusive `cfg(target_arch = "arm")` and `cfg(not(target_arch = "arm"))`. Arm versions pass a vector of signed negative shift counts for right shifts or positive counts for left shifts; non-Arm versions generally pass immediate `i32` shift amounts where the AArch64 LLVM intrinsic expects one.
- Composition wrappers: several APIs are not direct intrinsics but are built from other public wrappers in this file. Examples include `vpadal_u*` on AArch64 (`simd_add(vpaddl_*(b), a)`), `vqdmlal_*` (`vqaddq_*` plus `vqdmull_*`), `vqdmlsl_*` (`vqsubq_*` plus `vqdmull_*`), scalar multiply wrappers (`vdup*` plus vector multiply), fixed left shifts (`vdup*` plus variable `vqshl*`), and high-narrow forms (`vraddhn_*` plus `vcombine_*`).

## State and Invariants

There is no runtime mutable state, allocation, I/O, or shared global state in this chunk. The persistent invariants are type-level and compile-time:

- Every public wrapper assumes the caller is executing with the declared target features, usually `#[target_feature(enable = "neon")]`, sometimes plus `fp16`, `v7`, or `v8`.
- Const generic lane/shift parameters are constrained with `static_assert_uimm_bits!` or range-based `static_assert!`. Lane widths are tied to vector shape: for example 2-bit lane indices for 4-lane 16-bit vectors, 1-bit for 2-lane 32-bit vectors, and 3-bit for 8-lane 16-bit vectors.
- Fixed right shifts validate `N >= 1` and an element-width-specific upper bound. The implementation represents right shifts as negative shift counts in Arm vector-count forms.
- The unsigned wrappers that use `transmute` rely on equal vector layout between signed and unsigned aliases with the same lane count and element width.
- Big-endian wrappers rely on symmetric lane reversal before and after LLVM calls to preserve the user-visible NEON lane order.

## Dependencies

Visible dependencies in this chunk include:

- Vector type aliases such as `int8x8_t`, `int16x8_t`, `int32x4_t`, `int64x2_t`, `uint8x16_t`, `float16x4_t`, and `float32x4_t`, defined elsewhere in the NEON module.
- LLVM intrinsic declarations inside `unsafe extern "unadjusted"` blocks, selected with `#[link_name = "..."]`.
- SIMD helper operations and macros: `simd_add`, `simd_saturating_add`, `simd_saturating_sub`, `simd_shuffle!`, `transmute`, `static_assert!`, and `static_assert_uimm_bits!`.
- Local NEON helpers defined elsewhere in this generated file: `priv_vpadal*`, `vpaddl*`, `vdup*`, `vdupq*`, `vdup_lane*`, `vdup_laneq*`, `vgetq_lane*`, `vcombine*`, `vqdmull*`, `vqdmulh*`, `vqrdmulh*`, `vqshl*`, `vqsub*`, and `vraddhn*`.
- Test-only `assert_instr` attributes that bind functions to expected assembly mnemonics such as `uadalp`, `addp`, `saddlp`, `uaddlp`, `fmaxp`, `smaxp`, `uminp`, `sqabs`, `sqadd`, `sqdmlal`, `sqdmulh`, `sqrdmulh`, `sqrshl`, `sqrshrn`, `uqshrn`, `sqshl`, `uqshl`, `sqshlu`, `sqsub`, `raddhn`, and `frecpe`.

## Risks and Edge Cases

- The chunk contains many duplicate public function names gated by mutually exclusive `cfg` attributes. Any incorrect cfg condition could create duplicate definitions or missing APIs for a target.
- Big-endian variants are manually lane-reordered. A wrong shuffle mask would compile and call the expected LLVM intrinsic but return lanes in the wrong order.
- Several unsigned APIs are implemented through signed APIs plus `transmute`. This is safe only if vector layout and operation semantics are bit-equivalent for the specific instruction family; semantic drift in the signed helper would affect unsigned wrappers.
- Fixed shift wrappers differ between Arm and non-Arm LLVM intrinsic signatures. The Arm versions pass constant vectors, while non-Arm versions often pass an immediate `i32`; changing one side without the other can create cross-target behavior mismatches.
- Const generic validation is critical for immediate-encoded instructions. Incorrect bounds could accept unencodable shifts/lanes or reject legal ones.
- Many wrappers are stable on non-Arm targets but unstable on `target_arch = "arm"`. Stability attributes are part of the public API contract and must remain aligned with upstream feature gates.
- Half-precision reciprocal and pairwise add wrappers exclude `arm64ec` despite having some `cfg_attr` references to `arm64ec` link names. The outer `#[cfg(not(target_arch = "arm64ec"))]` is part of the availability contract.
- Composition wrappers such as `vqdmlal_*` and `vqdmlsl_*` depend on the optimizer recognizing and lowering composed operations to the expected single instruction where `assert_instr` requires it.

## Unresolved Cross-Chunk References

- The chunk starts after code for signed `vpadal*` variants. The first visible statement belongs to the tail of a previous function, so the full signed add-accumulate-long context is in the prior chunk.
- `priv_vpadal_u8`, `priv_vpadalq_u8`, `priv_vpadal_u16`, `priv_vpadalq_u16`, `priv_vpadal_u32`, and `priv_vpadalq_u32` are referenced for `target_arch = "arm"` but not defined in this line range.
- Base helpers used by composition wrappers, including `vqdmull_*`, `vqsubq_*`, `vdup*`, `vgetq_lane*`, `vcombine*`, and `vraddhn_*`, are partially inside this chunk and partially outside it depending on function order.
- The reciprocal-estimate unsigned family begins after this chunk. Line 41931 is inside the documentation/attribute prelude for `vrecpe_u32`, so the API body and subsequent reciprocal-step/refinement functions must be handled by the next chunk.
- Module-level imports, vector type definitions, macro definitions, feature-gate setup, and any generator provenance are outside this chunk.



### chunk_1c9d26528604_0007 lines 41932-49242

# Chunk Research: chunk_1c9d26528604_0007

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 41932-49242

## Scope

This chunk covers the tail of the reciprocal estimate group, the reciprocal-step group, a large generated block of NEON vector reinterpret casts, and the beginning of the `vrev16*` byte-lane reversal group. It starts inside the attributes for `vrecpe_u32` and ends after the documentation line for `vrev16q_u8`, before that function's full declaration/body appears.

## APIs

- Reciprocal estimate wrappers:
  - `vrecpe_u32(uint32x2_t) -> uint32x2_t`
  - `vrecpeq_u32(uint32x4_t) -> uint32x4_t`
- Reciprocal-step wrappers:
  - `vrecps_f16(float16x4_t, float16x4_t) -> float16x4_t`
  - `vrecpsq_f16(float16x8_t, float16x8_t) -> float16x8_t`
  - `vrecps_f32(float32x2_t, float32x2_t) -> float32x2_t`
  - `vrecpsq_f32(float32x4_t, float32x4_t) -> float32x4_t`
- Reinterpret cast wrappers:
  - `vreinterpret*` and `vreinterpretq*` functions converting between equal-width NEON vector representations.
  - Covered families include conversions among `float16x{4,8}_t`, `float32x{2,4}_t`, signed integer vectors, unsigned integer vectors, polynomial vectors `poly8`, `poly16`, `poly64`, and AES polynomial aggregate `p128`.
  - The fp16 reinterpret APIs are gated away from `arm64ec` with `#[cfg(not(target_arch = "arm64ec"))]`.
  - The `p128`-based reinterpret APIs require stronger feature gates in some cases, especially `#[target_feature(enable = "neon,aes")]` for `p128` inputs or outputs near the end of the reinterpret block.
- Reversal wrappers begun in this chunk:
  - `vrev16_p8`, `vrev16_s8`, `vrev16_u8`
  - `vrev16q_p8`, `vrev16q_s8`
  - The chunk includes only the documentation and initial attributes for `vrev16q_u8`.

## Control Flow

- The reciprocal APIs are thin safe public wrappers around local `unsafe extern "unadjusted"` LLVM intrinsic declarations. The only runtime action is a direct call to the declared backend intrinsic.
- `vrecpe_u32`/`vrecpeq_u32` select LLVM symbol names by architecture:
  - ARM: `llvm.arm.neon.vrecpe.v2i32` / `llvm.arm.neon.vrecpe.v4i32`
  - AArch64 or Arm64EC: `llvm.aarch64.neon.urecpe.v2i32` / `llvm.aarch64.neon.urecpe.v4i32`
- `vrecps_*` similarly map to ARM `llvm.arm.neon.vrecps.*` or AArch64 `llvm.aarch64.neon.frecps.*` symbols.
- Reinterpret wrappers are direct `unsafe { transmute(a) }` bodies. They have no branches, no loops, and no computation beyond bit reinterpretation.
- The `vrev16*` functions are split by target endian:
  - Little-endian versions apply one `simd_shuffle!` to swap adjacent byte lanes.
  - Big-endian versions reverse the whole vector, apply the adjacent-byte swap, then reverse the result back. This three-shuffle pattern preserves the logical Arm intrinsic semantics under big-endian lane layout.

## State

- No persistent state, global variables, heap allocation, mutation outside local temporaries, or side effects are introduced.
- Local state appears only in big-endian `vrev16*` implementations as temporary `let a` and `let ret_val` values between `simd_shuffle!` calls.
- All API behavior depends on compile-time configuration attributes rather than runtime state.

## Dependencies

- NEON vector typedefs from surrounding module context: `uint32x2_t`, `uint32x4_t`, `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, integer vector aliases, polynomial vector aliases, and `p128`.
- `core::mem::transmute` or equivalent imported `transmute` symbol from the surrounding file for reinterpret casts.
- `simd_shuffle!` macro for `vrev16*` lane permutation.
- Rust target attributes and stability gates:
  - `#[target_feature(enable = "neon")]`
  - `#[target_feature(enable = "neon,fp16")]`
  - `#[target_feature(enable = "neon,aes")]`
  - ARM-specific `#[cfg_attr(target_arch = "arm", target_feature(enable = "v7"))]` or `v8`
  - Stability split between non-ARM stable `neon_intrinsics` / `stdarch_neon_fp16` and ARM unstable `stdarch_arm_neon_intrinsics`.
- Test-only `assert_instr` attributes expect instruction mnemonics such as `vrecpe`, `urecpe`, `vrecps`, `frecps`, `nop`, and `rev16`.
- Backend dependency on LLVM NEON intrinsic names for reciprocal operations.

## Risks

- This is generated code with many mechanically similar signatures; the main risk is a mismatched source or destination vector type in a `transmute` wrapper. Such a mismatch could silently produce the wrong public ABI or fail compilation if sizes differ.
- The `unsafe extern "unadjusted"` declarations are tightly coupled to LLVM intrinsic names and vector signatures. Any backend rename or signature change would break these wrappers.
- `transmute` assumes equal-sized vector representations. That is intended for NEON reinterpret intrinsics, but correctness depends on the vector typedef layout contract outside this chunk.
- `p128` conversions are especially sensitive to feature gating. Some use only `neon`/`v7`, while the final `p128` input/output conversions use `neon,aes`/`v8`; inconsistent gating would create availability or codegen mismatches across targets.
- Big-endian `vrev16*` behavior depends on the generated reverse/swap/reverse shuffle masks. Any mask typo would be architecture-specific and easy to miss on common little-endian test hosts.
- `arm64ec` exclusions for fp16 reinterpret and reciprocal-step fp16 APIs mean callers may see target-specific API surface differences.

## Unresolved Cross-Chunk References

- Lines before 41932 contain the documentation and preceding context for `vrecpe_u32`; this chunk starts at its `cfg_attr` block.
- The file-level imports/aliases for vector types, `p128`, `transmute`, and `simd_shuffle!` are outside this chunk.
- The generator source that produced this repetitive API matrix is outside this chunk; this report only describes the generated output.
- The `vrev16q_u8` API begins at line 49242 with documentation and continues in the next chunk. Its function attributes, endian-split implementations, and shuffle masks need next-chunk review.
- Later `vrev16`, `vrev32`, `vrev64`, and additional reversal families are likely adjacent but not visible here.


### chunk_f64997a2d466_0008 lines 49243-56083

# Chunk Research: chunk_f64997a2d466_0008

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 49243-56083

## Scope

This chunk is a generated Rust `core_arch` NEON intrinsic block. It starts in the middle of the `vrev16q_u8` documentation/definition pair and ends in the middle of the `vshll_n_s8` definition. The visible code exports many `pub fn` wrappers for Arm NEON operations plus a small group of private ARM-only shift-insert helpers.

The covered intrinsic families are:

- Reverse/swap element order: `vrev16q_u8`, many `vrev32*`, many `vrev64*`, plus fp16 `vrev64_f16`/`vrev64q_f16`.
- Rounding arithmetic and shifts: `vrhadd*`, `vrshl*`, immediate `vrshr*_n_*`, `vrshrn_n_*`, `vrsra*_n_*`, and `vrsubhn*`.
- Reciprocal square-root estimates/steps: `vrsqrte*` and `vrsqrts*` for f16, f32, and u32 estimate forms.
- Lane insertion: `vset_lane_*` and `vsetq_lane_*` for float, signed, unsigned, and polynomial lane types.
- SHA/SHA256 crypto: `vsha1cq_u32`, `vsha1h_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`, `vsha256h2q_u32`, `vsha256hq_u32`, `vsha256su0q_u32`, and `vsha256su1q_u32`.
- ARM-only private helpers: `vshiftlins_v*` and `vshiftrins_v*`.
- Shift-left operations: immediate `vshl_n_*`/`vshlq_n_*`, variable `vshl_*`/`vshlq_*`, and the first visible shift-left-long definitions `vshll_n_s16`, `vshll_n_s32`, and the start of `vshll_n_s8`.

## APIs And Attributes

Most visible items are public intrinsic wrappers with signatures over NEON vector aliases such as `int8x8_t`, `uint32x4_t`, `float32x4_t`, `poly16x8_t`, and scalar lane values (`i8`, `u32`, `f32`, `p64`, `f16`). Immediate forms use const generics, usually with `#[rustc_legacy_const_generics(...)]` to preserve the legacy intrinsic call syntax.

Common attributes and gates in this chunk:

- `#[inline]` on all visible wrappers.
- `#[target_feature(enable = "neon")]` for ordinary NEON operations.
- `#[cfg_attr(target_arch = "arm", target_feature(enable = "v7"))]` for ARMv7 NEON wrappers.
- `#[cfg_attr(target_arch = "arm", target_feature(enable = "v8"))]` on fp16 and crypto forms that need newer ARM features.
- `#[target_feature(enable = "neon,fp16")]` for fp16 vector operations, commonly also `#[cfg(not(target_arch = "arm64ec"))]`.
- `#[target_feature(enable = "sha2")]` for SHA/SHA256 crypto intrinsics.
- `#[target_feature(enable = "neon,aes")]` on some polynomial 64-bit lane insertion forms.
- Stability split: non-ARM targets are mostly `stable(feature = "neon_intrinsics", since = "1.59.0")`, crypto wrappers use `stable(feature = "aarch64_neon_crypto_intrinsics", since = "1.72.0")`, fp16 estimate/step wrappers use `stable(feature = "stdarch_neon_fp16", since = "1.94.0")`, and ARM wrappers are generally `unstable(feature = "stdarch_arm_neon_intrinsics", issue = "111800")`.
- Test-only `assert_instr(...)` attributes encode expected instruction lowering, with ARM mnemonics such as `vrev32.8`, `vrhadd`, `vrsqrte`, `vshl`, and AArch64 mnemonics such as `rev32`, `urhadd`, `frsqrte`, `sshl`, `ushl`, `sha1c`, and `sha256h`.

The same Rust intrinsic name is often defined twice under mutually exclusive `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`, so there are duplicate-looking signatures that are not simultaneously compiled.

## Implementation Patterns

Reverse intrinsics are implemented with `simd_shuffle!`. Little-endian definitions directly express the architectural lane permutation. Big-endian definitions usually reverse the whole vector first, apply the little-endian logical permutation, then reverse the result back. This pattern appears throughout `vrev16q_u8`, `vrev32*`, `vrev64*`, and fp16 reverse functions.

Lane insertion wrappers use `static_assert_uimm_bits!(LANE, bits)` to constrain the const lane index, then call `simd_insert!`. Big-endian versions shuffle the vector before and after insertion to preserve Arm's lane numbering semantics. Lane bit widths are type-dependent: 1 bit for two-lane 64-bit vectors, 2 bits for four-lane vectors, 3 bits for eight-lane vectors, and 4 bits for sixteen-lane byte vectors.

Immediate shift wrappers validate `N` at compile time. `vshl_n_*` uses `static_assert_uimm_bits!` and lowers to `simd_shl(a, vdup*_n_*(N as _))`. `vrshr*_n_*` validates `1..=lane_width` and delegates to variable rounding shifts by duplicating `-N` into the signed shift-count vector. `vrsra*_n_*` validates the same range and computes `simd_add(a, vrshr*_n_*(b))`.

Narrowing and high-half operations mix direct LLVM intrinsic calls with type reinterpretation. Signed `vrshrn_n_s*` has separate ARM and non-ARM definitions: ARM passes a vector of negative shift counts to `llvm.arm.neon.vrshiftn.*`, while non-ARM passes an immediate `i32` to `llvm.aarch64.neon.rshrn.*`. Unsigned `vrshrn_n_u*` wrappers transmute through the signed versions. Signed `vrsubhn_s*` calls LLVM intrinsics directly, while unsigned `vrsubhn_u*` transmutes through signed wrappers.

Floating reciprocal square-root estimate/step wrappers are thin `unsafe extern "unadjusted"` calls into target-specific LLVM intrinsics. The f16 forms require `neon,fp16` and exclude `arm64ec`; f32 and u32 forms require ordinary NEON.

SHA and SHA256 wrappers call target-specific LLVM crypto intrinsics. Little-endian versions pass vector arguments directly. Big-endian versions shuffle `uint32x4_t` inputs with `[3, 2, 1, 0]`, call the intrinsic, then shuffle the result back. `vsha1h_u32` is scalar and has no endian-specific duplicate.

The private ARM-only `vshiftlins_v*` and `vshiftrins_v*` helpers wrap `llvm.arm.neon.vshiftins.*`, passing a vector constant of `N` for left insert or `-N` for right insert. They are not public APIs but can be used by other generated wrappers in nearby chunks.

## Control Flow

There is no complex branching or runtime state machine. Runtime flow in each wrapper is direct:

1. Compile-time cfg attributes select the target architecture, endian variant, stability, and feature gates.
2. Const generic immediates are checked using `static_assert!` or `static_assert_uimm_bits!`.
3. The wrapper either performs a local SIMD operation (`simd_shuffle!`, `simd_insert!`, `simd_shl`, `simd_add`, `simd_cast`, `transmute`) or declares a small target-specific `unsafe extern "unadjusted"` LLVM intrinsic and calls it.
4. Big-endian variants add pre/post lane shuffles around the same logical operation.

Several public wrappers depend on earlier public wrappers in this same chunk: for example, `vrsra*_n_*` calls `vrshr*_n_*`, and unsigned `vrshrn_n_u*` calls signed `vrshrn_n_s*` through `transmute`.

## State And Data

The chunk introduces no mutable global state and no persistent data structures. The only local state is temporary vector values such as `a`, `b`, `ret_val`, and endian-normalized arguments. Immediate constants are encoded through const generics and constant vector constructors such as `int16x8_t([-N as i16; 8])`.

Semantic state is mostly compile-time:

- Target architecture and endian cfgs determine which definition of a duplicated intrinsic exists.
- Target features determine whether callers may invoke a wrapper safely.
- Const generic bounds define valid lanes and shift distances.
- LLVM `link_name` attributes define the backend intrinsic contract that these wrappers rely on.

## Dependencies

Visible dependencies include:

- Vector/scalar aliases such as `int8x8_t`, `uint64x2_t`, `float16x8_t`, `poly64x2_t`, `f16`, `p8`, `p16`, and `p64`, defined outside this chunk.
- SIMD compiler intrinsics/macros: `simd_shuffle!`, `simd_insert!`, `simd_shl`, `simd_add`, `simd_cast`, and `transmute`.
- Immediate validation macros: `static_assert!` and `static_assert_uimm_bits!`.
- Duplication helpers used as shift-count vector constructors: `vdup_n_*` and `vdupq_n_*`.
- LLVM NEON intrinsic symbols selected by `link_name`, including `llvm.arm.neon.*`, `llvm.aarch64.neon.*`, and `llvm.aarch64.crypto.*`.
- Architecture cfgs for `target_arch = "arm"`, `aarch64`, and `arm64ec`, plus `target_endian`.
- Test infrastructure for `assert_instr`.

Cross-wrapper dependencies visible in the chunk include:

- `vrshr*_n_*` depends on `vrshl*`/`vrshlq*` and `vdup*_n_*`.
- `vrsra*_n_*` depends on `vrshr*_n_*` and `simd_add`.
- Unsigned `vrshrn_n_u*` depends on signed `vrshrn_n_s*`.
- Unsigned `vrsubhn_u*` depends on signed `vrsubhn_s*`.
- `vshll_n_s16` and `vshll_n_s32` depend on `simd_cast`, `simd_shl`, and widened `vdupq_n_s*` helpers.

## Risks And Edge Cases

- The range starts after the first doc line for `vrev16q_u8`; a chunk-local parser will see an incomplete attribute block at the top.
- The range ends inside `vshll_n_s8`; line 56083 contains `static_assert!(N >= 0 && N <= 8);`, but the return expression and closing brace are outside this chunk.
- Duplicate public function names are intentional because of mutually exclusive cfgs. Removing or changing an endian cfg would create duplicate definitions or silently drop one endian implementation.
- Big-endian support relies on exact shuffle masks. A single lane-index error would preserve type correctness but change architectural semantics.
- Many wrappers are thin `unsafe extern "unadjusted"` calls. Type signatures and `link_name` strings must exactly match LLVM's expected intrinsic ABI.
- Const generic ranges are part of the API contract. Immediate shifts use different bounds from lane insertion, and narrowing shifts have narrower legal ranges than full-width shifts.
- Unsigned narrow/high-half wrappers reuse signed implementations with `transmute`; this is compact but depends on equal vector layouts and bitwise-equivalent instruction semantics.
- fp16 and crypto wrappers have stricter feature gates and stability histories. Accidentally broadening them could expose unsupported instructions on ARM, AArch64, or `arm64ec`.
- The generated doc strings for some SHA256 functions say "SHA1 schedule update" even when the linked intrinsic is SHA256. This appears to be generated documentation inconsistency rather than control-flow behavior, but it can mislead readers.

## Unresolved Cross-Chunk References

- The immediately preceding lines contain the start of the `vrev16q_u8` item whose doc attributes are already in progress at line 49243.
- The body and closing brace of `vshll_n_s8` continue after line 56083, and unsigned/remaining shift-left-long wrappers likely follow in the next chunk.
- Definitions of vector aliases, polynomial scalar aliases, `f16`, SIMD macros, assertion macros, and `vdup*_n_*` helpers are outside this chunk.
- The generator that emitted this large `generated.rs` file is outside this chunk, so the source of repeated patterns and doc text cannot be verified here.
- Test modules or compiletest harnesses that interpret `assert_instr` are outside this chunk.
- Public consumers of these intrinsics are external callers; this chunk only defines the wrappers and does not show higher-level algorithms using them.


### chunk_ea2e967a214b_0009 lines 56084-62392

# Chunk Research: chunk_ea2e967a214b_0009

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 56084-62392

## Scope

This chunk covers a generated block of Arm shared NEON intrinsics. It begins in the tail of the `vshll_n_*` immediate shift-left-long family, then defines immediate right shift, right shift narrow, shift-left/shift-right insert, shift-right-and-accumulate, and a large set of `vst1`, `vst2`, and beginning `vst3` store intrinsics. The selected range starts just after preceding attributes for `vshll_n_s8` and ends in the middle of the non-Arm `vst3` family, immediately after documentation for `vst3q_s8`.

## APIs

The public APIs in this chunk are architecture-gated NEON functions with Rust vector aliases such as `int8x8_t`, `uint32x4_t`, `poly16x8_t`, `float16x8_t`, and aggregate register structs like `int8x8x3_t`.

Shift and insert APIs:

- `vshll_n_s8`, `vshll_n_u8`, `vshll_n_u16`, `vshll_n_u32`: widen and shift left by const immediate `N`.
- `vshr_n_*` and `vshrq_n_*` for signed and unsigned 8/16/32/64-bit lanes: shift right by const immediate `N`.
- `vshrn_n_*`: shift right narrow from wider vectors to narrower vectors.
- `vsli_n_*`, `vsliq_n_*`, `vsri_n_*`, `vsriq_n_*`: Arm-only immediate shift insert operations for signed, unsigned, and polynomial vectors.
- `vsra_n_*`, `vsraq_n_*`: signed or unsigned shift-right-and-accumulate operations.

Store APIs:

- `vst1_*` and `vst1q_*`: store one vector/register worth of lanes to memory.
- `vst1_*_x2`, `_x3`, `_x4` and `vst1q_*_x2`, `_x3`, `_x4`: store multiple single-element structures from 2, 3, or 4 vector registers.
- `vst1_lane_*` and `vst1q_lane_*`: store a single lane selected by const `LANE`.
- `vst2_*`, `vst2q_*`: store multiple 2-element structures from two registers.
- `vst2_lane_*`, `vst2q_lane_*`: store selected lanes from two-register structures.
- The chunk begins the `vst3_*`/`vst3q_*` family, including f16, f32, s8, s16, and s32 Arm definitions plus f32 and s8 non-Arm definitions before the chunk boundary.

Most functions are decorated with `#[inline]`, `#[target_feature(enable = "neon")]`, Arm-specific `v7`/`v8`/`fp16`/`aes` requirements where needed, `#[rustc_legacy_const_generics(...)]` for immediate or lane parameters, stability attributes split between non-Arm stable NEON and Arm unstable NEON, and test-only `assert_instr` expectations.

## Control Flow

The functions are intentionally shallow wrappers. There are no loops, long-lived branches, or local state machines. Runtime control flow is mostly:

- Compile-time immediate validation through `static_assert!` or `static_assert_uimm_bits!`.
- Direct calls to Rust SIMD primitives such as `simd_shl`, `simd_shr`, `simd_add`, `simd_cast`, and `simd_extract!`.
- Direct calls to helper intrinsics or generated helper wrappers such as `vshiftlins_v*i*`, `vshiftrins_v*i*`, `vst1_v*i*`, and `vst1q_v*i*`.
- Target-specific `unsafe extern "unadjusted"` LLVM intrinsic declarations followed by a single call.
- Simple wrapper delegation using `transmute` for unsigned and polynomial variants that share signed integer storage implementations.

Signed `vshr_n_*` uses a notable special case: when shifting by the full lane width, it clamps the actual SIMD shift count to width minus one, preserving arithmetic-shift behavior for all-one or all-zero sign extension. Unsigned `vshr_n_*` instead returns an all-zero vector via the relevant `vdup*_n_u*` when `N` equals the lane width, avoiding an oversized LLVM shift and matching logical shift semantics.

`vsra_n_*`/`vsraq_n_*` compose existing shift wrappers with `simd_add(a, shifted_b)`, so their semantic correctness depends on the `vshr_n_*`/`vshrq_n_*` edge-case handling in the same chunk.

For store families, Arm and non-Arm code paths often expose the same Rust API name but use separate `#[cfg(target_arch = "arm")]` and `#[cfg(not(target_arch = "arm"))]` definitions. The LLVM intrinsic argument order differs: Arm variants commonly pass pointer first and sometimes a lane-size immediate at the end, while AArch64-style variants commonly pass vector operands first and pointer last. Some non-Arm `vst2`/`vst3` integer/f32 stores use `crate::core_arch::macros::interleaving_store!` instead of a raw LLVM intrinsic declaration.

## State and Memory Effects

There is no persistent module state. The only side effects are memory writes performed by unsafe store intrinsics.

Pointer writes in this chunk include:

- Raw vector stores through LLVM NEON store intrinsics.
- Scalar lane stores through direct `*a = simd_extract!(...)`.
- 64-bit two-register `vst2_s64` stores through `core::ptr::write_unaligned(a.cast(), b)`, with `vst2_u64` and `vst2_p64` delegating to it through `transmute`.
- Interleaved `vst2`/`vst3` stores through `interleaving_store!`, which writes lanes in structure-interleaved order.

The safety docs in this range are minimal and generally say only that the intrinsic is unsafe. Callers must supply valid writable pointers for the number and type of elements stored, respect aliasing and initialization requirements, and call these functions only when the required target features are available.

## Dependencies

Visible intra-file and crate dependencies include:

- Vector type aliases and aggregate vector structs defined elsewhere in the NEON module.
- `static_assert!`, `static_assert_uimm_bits!`, and `simd_extract!` macros.
- SIMD operations: `simd_shl`, `simd_shr`, `simd_add`, `simd_cast`.
- Lane/vector constructors such as `vdup_n_s8`, `vdupq_n_s16`, `vdup_n_u8`, and their width/type variants.
- Arm-only shift-insert helpers: `vshiftlins_v8i8`, `vshiftlins_v16i8`, `vshiftlins_v4i16`, `vshiftlins_v8i16`, `vshiftlins_v2i32`, `vshiftlins_v4i32`, `vshiftlins_v1i64`, `vshiftlins_v2i64`, plus matching `vshiftrins_*` helpers.
- `transmute` for signed/unsigned/polynomial reinterpretation and pointer type adaptation.
- `crate::mem::align_of` for Arm `vst1` alignment constants.
- `core::ptr::write_unaligned` for compact 64-bit pair stores.
- `crate::core_arch::macros::interleaving_store!` for selected `vst2`/`vst3` implementations.
- LLVM intrinsic symbols such as `llvm.arm.neon.vst1*`, `llvm.arm.neon.vst2*`, `llvm.aarch64.neon.st1*`, `llvm.aarch64.neon.st2*`, and `llvm.aarch64.neon.st3*`.

## Risks

- The chunk has many nearly identical generated wrappers with target-specific duplicate names. A wrong `cfg`, stability attribute, link name, or argument order would compile only for some targets and could silently miscompile stores.
- Full-width shifts are handled manually. Signed and unsigned right shifts intentionally diverge; changing this logic could affect edge values like `N == 8`, `16`, `32`, or `64`.
- Store intrinsics are unsafe but have sparse safety docs. Invalid pointers, insufficient output space, or aliasing violations are entirely caller responsibility.
- `transmute` is used heavily to reuse signed implementations for unsigned and polynomial types. This relies on equal vector layout and element width across aliases.
- Several `assert_instr(nop)` cases show operations expected to lower to simple stores or scalar writes rather than the named NEON instruction in some configurations; tests must account for backend lowering differences.
- The f16 APIs are guarded by the newer unstable `stdarch_neon_f16` feature and exclude `arm64ec` in this range. Cross-target availability must be reconciled with surrounding chunks.
- The selected range ends mid-family, so a per-file merge must not infer the complete `vst3` API set from this chunk alone.

## Unresolved Cross-Chunk References

- The opening `vshll_n_s8` attributes and documentation begin before line 56084; preceding chunk context is needed for its full annotation block.
- Type definitions for all NEON vector aliases and aggregate `x2`/`x3`/`x4` structs are outside this chunk.
- The definitions or imports of `simd_*`, `static_assert*`, `simd_extract!`, `interleaving_store!`, and the `vshiftlins_*`/`vshiftrins_*` helpers are outside this line range.
- The full `vst3` non-Arm family continues after line 62392, beginning with the documented `vst3q_s8` item whose body is not included here.
- Later chunks are needed to confirm whether unsigned, polynomial, lane, and wider `vst3`/`vst4` wrappers continue the delegation patterns established here.


### chunk_eae623345022_0010 lines 62393-69463

# Chunk Research: chunk_eae623345022_0010

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 62393-69463

## Scope and Boundaries

This chunk is a generated ARM NEON intrinsic section. It begins in the middle of the `vst3q_s8` documentation/attribute block and ends inside the big-endian implementation of `vuzpq_u32`, before that function's return-value endian reordering and closing brace. Neighboring chunks are needed for the full leading docs for `vst3q_s8` and the remainder of `vuzpq_u32` plus later `vuzp` variants.

Major API families in this range:

- `vst3*` and `vst4*`: unsafe interleaving store intrinsics, including lane forms and signed/unsigned/polynomial aliases.
- `vstrq_p128`: unsafe direct store of a 128-bit polynomial scalar.
- `vsub*`, `vsubhn*`, `vsubl*`, `vsubw*`: vector subtract, high-narrow subtract, long subtract, and wide subtract.
- `vsudot*`, `vusdot*`, `vusmmlaq_s32`: I8MM mixed signed/unsigned dot product and matrix multiply-accumulate helpers.
- `vtbl*` and `vtbx*`: ARM-only table lookup and extended table lookup helpers.
- `vtrn*`: transpose helpers for float, signed, unsigned, and polynomial vectors.
- `vtst*`: bitwise test-nonzero compare helpers.
- `vuzp*`: unzip helpers through the start of the big-endian `vuzpq_u32` implementation.

## APIs and Behavior

The `vst3`/`vst4` groups expose unsafe pointer-writing APIs. On non-`arm` targets many full-register signed/floating store forms delegate to `crate::core_arch::macros::interleaving_store!`, with element type, lane count, structure count, pointer, and tuple argument. On `arm`, many store forms call LLVM intrinsics via `unsafe extern "unadjusted"` declarations such as `llvm.arm.neon.vst4.p0.v8i16`; on AArch64-style targets, f16 and lane variants use `llvm.aarch64.neon.st3lane...`/`st4lane...` naming and pass vector operands before the pointer.

Unsigned and polynomial store APIs are mostly thin aliases over signed implementations using `transmute`, for example `vst3_u8 -> vst3_s8`, `vst4q_p16 -> vst4q_s16`, and p64/u64 forms through `vst3_s64` or `vst4_s64`. The 64-bit 3- and 4-structure stores are special-cased as `core::ptr::write_unaligned(a.cast(), b)` and have `assert_instr(nop)`, so they model layout storage rather than a dedicated NEON store instruction.

Lane stores use `const LANE: i32`, `#[rustc_legacy_const_generics]`, and `static_assert_uimm_bits!` to enforce lane immediate width. The bit width tracks the vector lane count: 1 bit for 2 lanes, 2 bits for 4 lanes, and 3 bits for 8 or 16 byte lanes. ARM versions pass `LANE` as `i32` plus an element-size immediate, while non-ARM versions pass `LANE as i64` into AArch64 LLVM intrinsics.

Plain `vsub*` APIs are safe wrappers around `unsafe { simd_sub(a, b) }` for f16, f32, signed integer, and unsigned integer vectors. The f16 variants require `neon,fp16`, are excluded on `arm64ec`, and are stable on non-ARM under `stdarch_neon_fp16`.

`vsubhn_*` computes high-narrow subtract by subtracting wide vectors, shifting right by half the source width, and `simd_cast`ing to the narrower vector type. `vsubhn_high_*` calls the corresponding `vsubhn_*`, then appends it to the supplied low half via `vcombine_*`. `vsubl_*` widens both inputs with `simd_cast` before subtracting; `vsubw_*` subtracts a widened narrow operand from an already-wide accumulator.

The I8MM dot-product lane helpers reinterpret the lane-source vector into 32-bit lanes, duplicate the selected lane with `vdup_lane*` or `vdup_laneq*`, reinterpret back to 8-bit lanes, then call the vector form (`vusdot_s32`/`vusdotq_s32`) or the opposite signedness wrapper. `vusdot_s32` and `vusdotq_s32` call LLVM `usdot` intrinsics directly on little endian; big-endian variants reverse input lanes, call the same intrinsic, then reverse the accumulated output. `vusmmlaq_s32` is a direct LLVM `usmmla` wrapper.

`vtbl1` through `vtbl4` and `vtbx1` through `vtbx4` define private ARM-only signed helper functions backed by `llvm.arm.neon.vtbl*`/`vtbx*`, then expose signed, unsigned, and polynomial public wrappers. Non-signed wrappers use `transmute` around the signed helpers. `vtbx4_s8` has separate little- and big-endian implementations; the big-endian path reverses `a`, every table vector, and `c`, calls the helper, then reverses the result.

`vtrn*` and `vuzp*` are implemented with `simd_shuffle!` plus `transmute` into `*x2_t` tuple structs. Every covered `vtrn`/`vuzp` family has little-endian and big-endian definitions. Little-endian paths use direct shuffle masks. Big-endian paths reverse each input vector first, apply the same logical shuffle, then reverse each result field before returning.

`vtst*` APIs compute `(a & b) != 0` lane-wise. They use `simd_and`, construct a zero vector of the matching scalar type, `transmute` it to the public vector type where needed, and return the unsigned mask vector from `simd_ne`.

## Control Flow and State

The functions are stateless generated wrappers. Control flow is local and branch-free at runtime; variation is selected by `cfg` and `cfg_attr` at compile time for target architecture, endianness, feature availability, test instruction assertions, stability attributes, and `arm64ec` exclusions. Most functions either:

- call a macro or LLVM intrinsic directly,
- adapt public type variants by `transmute` and delegate to a base signed implementation,
- compose lower-level intrinsics such as `vsubhn_*` plus `vcombine_*`,
- or build explicit SIMD shuffle masks for transpose/unzip/endian correction.

The only memory mutation in this chunk occurs in unsafe store APIs writing through caller-provided raw pointers (`vst3*`, `vst4*`, `vstrq_p128`) and the internal local mutation of tuple fields in big-endian shuffle implementations.

## Dependencies

This chunk depends on vector aliases and tuple structs defined elsewhere, including `int*`, `uint*`, `float*`, `poly*`, `p8`, `p16`, `p64`, `p128`, and f16 vector types. It also relies on:

- `crate::core_arch::macros::interleaving_store!`
- `static_assert_uimm_bits!`
- `simd_sub`, `simd_shr`, `simd_cast`, `simd_and`, `simd_ne`, and `simd_shuffle!`
- `transmute`
- `core::ptr::write_unaligned`
- helper intrinsics outside or across chunk boundaries such as `vcombine_*`, `vreinterpret*`, `vdup_lane*`, `vdup_laneq*`, `vusdot*`, and previously defined base `vst3*` functions
- LLVM NEON symbols declared in local `unsafe extern "unadjusted"` blocks

## Risks and Edge Cases

The pointer store APIs are unsafe and inherit raw-pointer risks: invalid, dangling, misaligned where not explicitly unaligned, or undersized destinations can cause undefined behavior. The direct `*a = b` in `vstrq_p128` additionally requires the destination pointer to satisfy Rust assignment requirements for `p128`.

The generated duplicate function names are separated by mutually exclusive `cfg` attributes, but edits that disturb those guards could create duplicate definitions or missing target coverage. This is especially delicate for functions split by `target_arch = "arm"` vs `not(target_arch = "arm")`, `target_endian`, and `arm64ec`.

Lane APIs rely on compile-time lane immediates. Any mismatch between `static_assert_uimm_bits!`, vector width, LLVM intrinsic signature, and the documented Arm intrinsic would either reject valid lanes or allow invalid immediates.

The signed/unsigned/polynomial aliases depend on layout equivalence across vector tuple wrapper types. These `transmute` chains are compact but make representation changes in type definitions risky.

Big-endian implementations are mask-heavy and easy to regress. The table lookup, dot-product, transpose, and unzip paths manually reverse inputs and outputs to preserve architectural lane semantics.

The line range ends before `vuzpq_u32` is complete, so local review cannot confirm that the big-endian path finishes with the expected field reversals and `ret_val` return without looking into the next chunk.

## Unresolved Cross-Chunk References

- Leading documentation and possibly attributes for `vst3q_s8` begin before line 62393.
- Base store functions used by aliases, such as some `vst3_s8`/`vst3q_s8` context and earlier `vst3_f32` variants, are partially outside this chunk.
- `vuzpq_u32` big-endian implementation continues after line 69463.
- Definitions of vector tuple types, scalar polynomial types, SIMD helpers/macros, and LLVM symbol expectations are outside this generated slice.
- Some called helpers (`vcombine_*`, `vreinterpret*`, `vdup*`, and related dot-product/vector conversion functions) are defined elsewhere in the same oversized file and should be correlated by adjacent chunk reports.


### chunk_c9341669e644_0011 lines 69464-71136

# Chunk Research: chunk_c9341669e644_0011

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 69464-71136

## Scope

This chunk is the final span of the generated ARM shared NEON intrinsic source. It begins inside the closing big-endian implementation of `vuzpq_u32`, then covers the remaining polynomial `vuzp` intrinsics and a broad family of `vzip`/`vzipq` intrinsics. The source file itself ends at line 71136, exactly at the close of the big-endian `vzipq_p16` implementation.

The visible functions are pure vector lane rearrangement wrappers. They expose Rust functions named after Arm C intrinsics, use conditional compilation for target endian and architecture, and implement the operation through `simd_shuffle!` plus `transmute` into NEON pair-return structs.

## APIs

### Partial API at the chunk boundary

- Lines 69464-69468 close the big-endian `vuzpq_u32(a: uint32x4_t, b: uint32x4_t) -> uint32x4x2_t` body that started before this chunk. Only its final result re-reversal and return are visible here.

### Unzip intrinsics

The fully visible unzip functions interleave by extracting even lanes into the first result vector and odd lanes into the second result vector:

- `vuzp_p8(a: poly8x8_t, b: poly8x8_t) -> poly8x8x2_t`
- `vuzpq_p8(a: poly8x16_t, b: poly8x16_t) -> poly8x16x2_t`
- `vuzp_p16(a: poly16x4_t, b: poly16x4_t) -> poly16x4x2_t`
- `vuzpq_p16(a: poly16x8_t, b: poly16x8_t) -> poly16x8x2_t`

Each has separate little-endian and big-endian definitions guarded by `#[cfg(target_endian = "...")]`. These functions require NEON and, for 32-bit Arm, also enable `v7`. On non-Arm targets in this file's supported set they are stable under `neon_intrinsics` since Rust 1.59.0; on `target_arch = "arm"` they remain under `stdarch_arm_neon_intrinsics`.

### Zip intrinsics

The visible zip functions combine alternating lanes from the two input vectors into pair-return structs:

- Half precision: `vzip_f16` and `vzipq_f16`, guarded by `#[target_feature(enable = "neon,fp16")]`, stable under `stdarch_neon_fp16` since Rust 1.94.0 on non-Arm targets, and excluded on `arm64ec`.
- 32-bit scalar-width vectors: `vzip_f32`, `vzip_s32`, and `vzip_u32`.
- 8-bit and 16-bit short vectors: `vzip_s8`, `vzip_s16`, `vzip_u8`, `vzip_u16`, `vzip_p8`, and `vzip_p16`.
- 128-bit vectors: `vzipq_f32`, `vzipq_s8`, `vzipq_s16`, `vzipq_s32`, `vzipq_u8`, `vzipq_u16`, `vzipq_u32`, `vzipq_p8`, and `vzipq_p16`.

All fully visible functions are `pub fn`, `#[inline]`, and use Arm documentation links in `#[doc]` attributes. Test-only `assert_instr` attributes encode expected instruction selection: `vuzp` or `uzp1`/`uzp2` for unzip; `vzip`, `vzip.16`, `vtrn`, or `vorr` on Arm depending on width; and `zip1`/`zip2` on AArch64/Arm64EC.

## Control Flow

The functions have no data-dependent branches or loops. Control flow is almost entirely compile-time:

- Target endian chooses one of two duplicate definitions with the same public intrinsic name and type signature.
- Target architecture attributes choose stabilization metadata, required target features, and test instruction assertions.
- `vzip_f16` and `vzipq_f16` add `#[cfg(not(target_arch = "arm64ec"))]`, so these APIs are absent for Arm64EC even though many other functions in this chunk include Arm64EC test assertions.

Within each function body, the little-endian path is a straight-line sequence:

1. Build `a0` with a constant `simd_shuffle!` mask over `a` and `b`.
2. Build `b0` with the companion constant mask.
3. Return `transmute((a0, b0))` as the relevant `...x2_t` tuple struct type.

The big-endian path wraps the same conceptual shuffle with lane-order correction:

1. Reverse lanes of each input vector with `simd_shuffle!(a, a, [...])` and `simd_shuffle!(b, b, [...])`.
2. Apply the same operation-specific lane-selection pattern used by the little-endian form.
3. `transmute` the two temporary vectors into the pair-return struct.
4. Reverse each result field, then return the adjusted struct.

The shuffle masks encode the operation width:

- 2-lane 32-bit `vzip_*32` uses `[0, 2]` and `[1, 3]`.
- 4-lane 16/32-bit results commonly use `[0, 4, 1, 5]` and `[2, 6, 3, 7]`.
- 8-lane 8/16-bit or q16 results use `[0, 8, 1, 9, 2, 10, 3, 11]` and `[4, 12, 5, 13, 6, 14, 7, 15]`.
- 16-lane q8 results use `[0, 16, 1, 17, ... 7, 23]` and `[8, 24, 9, 25, ... 15, 31]`.
- `vuzp` uses even-lane and odd-lane masks such as `[0, 2, 4, ...]` and `[1, 3, 5, ...]`.

## State and Data Ownership

There is no persistent state, heap allocation, mutation outside local temporaries, or memory ownership transfer. Each function takes fixed-size SIMD vector values by value and returns a fixed-size pair struct by value.

The only local mutation appears in big-endian implementations after `transmute`: `let mut ret_val` is used so the two tuple fields can be replaced by lane-reversed versions. This mutation is local to the return construction and has no observable aliasing.

The unsafe blocks rely on compile-time lane masks, vector type layouts, and the pair-return structs having layouts compatible with a two-vector tuple. The code does not dereference raw pointers or access memory directly.

## Dependencies

The chunk depends on definitions and compiler features established elsewhere in `core_arch` and the Rust compiler:

- NEON vector aliases such as `poly8x8_t`, `poly8x16_t`, `poly16x4_t`, `poly16x8_t`, `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `int8x8_t`, `int8x16_t`, `int16x4_t`, `int16x8_t`, `int32x2_t`, `int32x4_t`, `uint8x8_t`, `uint8x16_t`, `uint16x4_t`, `uint16x8_t`, `uint32x2_t`, and `uint32x4_t`.
- Pair-return struct aliases such as `poly8x8x2_t`, `poly8x16x2_t`, `poly16x4x2_t`, `poly16x8x2_t`, `float16x4x2_t`, `float16x8x2_t`, `float32x2x2_t`, `float32x4x2_t`, and the corresponding signed/unsigned integer pair types.
- `simd_shuffle!`, which provides compile-time vector lane selection across two input vectors.
- `transmute`, imported earlier in the file, used to reinterpret a two-vector tuple as the generated NEON pair type.
- `#[target_feature]`, `#[cfg]`, `#[cfg_attr]`, stability attributes, and the stdarch test-only `assert_instr` machinery.

## Risks and Maintenance Notes

- The line range starts in the middle of a function. A chunk-local reader cannot fully validate `vuzpq_u32`; the opening attributes, signature, input reversal, and initial shuffle masks are before line 69464.
- The generated little-endian and big-endian duplicate definitions share names and signatures. Any generator or manual edit must keep the `cfg(target_endian)` guards mutually exclusive or the file would define duplicate Rust items.
- The big-endian correction is easy to break because it depends on reversing inputs before the logical operation and reversing each returned vector after `transmute`. Omitting either side would preserve type correctness while changing lane semantics.
- The implementation assumes the pair-return `...x2_t` structs are layout-compatible with `(vector, vector)` for `transmute`. A change to type definitions outside this chunk would affect every function here.
- `simd_shuffle!` masks are width-specific. Copying masks across 8-, 16-, and 32-bit element families can compile only when lengths match, but semantically wrong lane order may still pass type checking in same-width families.
- Instruction assertions vary by type and architecture. Some zip intrinsics assert `vtrn` or `vorr` on 32-bit Arm rather than the mnemonic in the function name, so tests are intentionally tied to backend lowering choices and not just source-level operation names.
- FP16 intrinsics are feature-gated separately from regular NEON and excluded for Arm64EC. Consumers or documentation generators should not infer that every function in this zip family has the same target coverage.
- This is generated source. The practical maintenance path is likely to adjust the generator or intrinsic specification rather than editing this block directly.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the big-endian `vuzpq_u32` implementation whose closing lines appear at 69464-69468.
- Earlier chunks define the imports, vector type aliases, pair-return structs, target module context, and most of the larger `vtrn` and `vuzp` families that establish the pattern reused here.
- The generator or source specification that produced this repeated intrinsic block is outside this chunk; it is needed to understand why particular Arm test assertions are chosen for each type.
- The runtime and codegen behavior of `simd_shuffle!`, `transmute`, `#[target_feature]`, and `assert_instr` is provided by Rust compiler/stdarch infrastructure outside this source range.
- There is no following chunk for this file: the requested range ends at the physical end of `generated.rs`.


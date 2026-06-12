# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_67018c717f77_0001: lines 1-5440
- chunk_b0d912755d8b_0002: lines 5441-10211
- chunk_1677ce844622_0003: lines 10212-15880
- chunk_b7f221f49f60_0004: lines 15881-20922
- chunk_81caa992fbc9_0005: lines 20923-23881

## Synthesized Findings

### chunk_67018c717f77_0001 lines 1-5440

# Chunk Research: chunk_67018c717f77_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 1-5440

## Scope

This chunk is the opening segment of an automatically generated AArch64 SVE2 intrinsic wrapper file. It begins with the generation warning and regeneration command, enables `#![allow(improper_ctypes)]`, conditionally imports `stdarch_test::assert_instr` for tests, and imports sibling definitions with `use super::*`.

All public APIs in this range are `#[inline]`, `#[target_feature(enable = "sve,sve2")]`, and unstable under `stdarch_aarch64_sve` issue `145052`. The APIs expose Rust functions named after Arm SVE/SVE2 ACLE intrinsics and generally lower to `llvm.aarch64.sve.*` intrinsics through local `unsafe extern "unadjusted"` declarations.

## API Families Covered

- Lines 15-716: absolute-difference families: `svaba_*`, `svabalb_*`, `svabalt_*`, `svabdlb_*`, and `svabdlt_*` for signed and unsigned integer vectors, plus scalar `_n_` forms.
- Lines 719-902: pairwise add-and-accumulate long `svadalp_*_{m,x,z}` for signed and unsigned widening accumulation.
- Lines 905-990: unsigned add-with-carry long bottom/top `svadclb_*` and `svadclt_*`.
- Lines 993-1569: narrowing, long, bottom/top, bottom+top, and wide add helpers: `svaddhnb_*`, `svaddhnt_*`, `svaddlb_*`, `svaddlbt_*`, `svaddlt_*`, `svaddwb_*`, and `svaddwt_*`.
- Lines 1572-1773: pairwise add `svaddp_*_{m,x}` for floating-point, signed integer, and unsigned integer vector element widths.
- Lines 2040-2085: AES round and mix-column wrappers: `svaesd_u8`, `svaese_u8`, `svaesimc_u8`, and `svaesmc_u8`.
- Lines 2092-2993: bit-manipulation wrappers: `svbcax_*`, `svbdep_*`, `svbext_*`, `svbgrp_*`, `svbsl1n_*`, `svbsl2n_*`, and `svbsl_*`.
- Lines 2996-3469: complex arithmetic wrappers with const immediates: `svcadd_*`, `svcdot*`, and `svcmla*`.
- Lines 3473-3568: floating conversion wrappers: `svcvtlt_f64_f32_*`, `svcvtnt_f32_f64_*`, `svcvtx_f32_f64_*`, and `svcvtxnt_f32_f64_*`.
- Lines 3571-4048: bitwise XOR and interleaving XOR wrappers: `sveor3_*`, `sveorbt_*`, and `sveortb_*`.
- Lines 4051-4512: halving add `svhadd_*_{m,x,z}` and `_n_` scalar forms.
- Lines 4515-4587: histogram count/segment wrappers: `svhistcnt_*_z` and `svhistseg_*`.
- Lines 4590-5440: halving subtract and reversed halving subtract families: `svhsub_*_{m,x,z}` and the start of `svhsubr_*_{m,x,z}`. The chunk ends at the call expression inside `svhsubr_n_u32_x`.

## Control Flow

The control flow is intentionally shallow and generated. Direct vector forms declare a private LLVM intrinsic symbol inside the function and immediately call it in a small `unsafe` block. Scalar `_n_` variants duplicate the scalar operand with a type-matched `svdup_n_*` helper and call the vector form.

Predicate forms use a small wrapper hierarchy. `_m` forms are the intrinsic-backed implementation. `_x` forms generally delegate directly to `_m` with the same inputs. `_z` forms zero inactive lanes by selecting `op1` under `pg` and a zero vector otherwise, then call `_m`. Examples in this chunk use `svsel_*` with `svdup_n_*(0)` for integer types and `svdup_n_f32(0.0)` for a floating zeroing conversion case.

Unsigned variants often reuse signed LLVM intrinsic signatures because the underlying vector bit representation is identical. They convert inputs with `.as_signed()`, call a signed or signed-typed intrinsic wrapper, then return `.as_unsigned()`. This pattern is visible in many unsigned arithmetic, bit-manipulation, histogram, and halving operations.

Const-immediate complex arithmetic functions add compile-time guards before dispatch:

- `svcadd_*` accepts rotations `90` or `270`.
- `svcdot*` and `svcmla*` accept rotations `0`, `90`, `180`, or `270`.
- Lane forms validate `IMM_INDEX` ranges, commonly `0..=3` for 16-bit lanes and `0..=1` for 32-bit/64-bit accumulation shapes.

## State And Data

No mutable module state is introduced. Each function is pure from Rust's perspective except for target-feature requirements and reliance on LLVM codegen semantics. There are no structs, enums, static data, or caches in this range.

The important state is encoded in vector arguments, predicate masks, const immediates, and inactive/even lane passthrough values. Several top/narrowing functions preserve one half of an output vector through parameters named `even`, while bottom/top widening functions rely on the Arm instruction lane-selection semantics rather than explicit Rust-side lane indexing.

## Dependencies

This chunk depends on definitions imported by `use super::*`, including SVE vector and predicate types such as `svint8_t`, `svuint32_t`, `svfloat64_t`, `svbool_t`, element-width predicate aliases like `svbool2_t`, `svbool4_t`, and `svbool8_t`, and helper methods such as `.sve_into()`, `.as_signed()`, and `.as_unsigned()`.

It also depends on sibling intrinsic wrappers from outside this chunk or elsewhere in the module namespace:

- Scalar duplication helpers such as `svdup_n_s8`, `svdup_n_u32`, and `svdup_n_f32`.
- Predicate select helpers such as `svsel_s16`, `svsel_u64`, and related type-specific forms.
- `transmute_unchecked`, referenced directly or through `crate::intrinsics::transmute_unchecked` in floating conversion `_x` wrappers.
- Compile-time assertion macros `static_assert!` and `static_assert_range!`.
- Test-only `assert_instr` support from `stdarch_test`.

The generated wrappers bind to LLVM AArch64 SVE/SVE2 intrinsic names via `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`. The ABI is declared as `unsafe extern "unadjusted"`, which makes the exact vector ABI and LLVM symbol contract part of the correctness boundary.

## Risks

- The file is generated and explicitly says not to modify it directly. Manual edits risk being overwritten and should instead be made in `crates/stdarch-gen-arm/spec/` followed by regeneration.
- LLVM intrinsic symbol names, vector element widths, and Rust wrapper types must remain exactly aligned. Many unsigned wrappers intentionally call signed-typed externs; this is safe only because the signed/unsigned view is a bitcast over the same vector layout.
- Predicate conversion is width-sensitive. Functions operating on 16/32/64-bit elements often call externs expecting `svbool8_t`, `svbool4_t`, or `svbool2_t`; using `pg.sve_into()` with the wrong width would miscompile or fail codegen.
- `_z` forms implement zeroing in wrapper code through `svsel_*` rather than through distinct LLVM intrinsics. Their correctness depends on matching ACLE inactive-lane semantics and on using the right zero vector type.
- Const-immediate wrappers rely on `static_assert!` and `static_assert_range!` to reject invalid rotations and lane indexes. If those macros are unavailable or altered, invalid immediate values could reach LLVM intrinsic calls.
- Floating conversion `_x` wrappers use `transmute_unchecked` to synthesize inactive values from a differently shaped vector. This is a compact generated pattern but is sensitive to scalable vector layout assumptions.
- The chunk boundary is not a semantic boundary. Line 5440 is inside the body of `svhsubr_n_u32_x`; the closing brace and following `svhsubr_u32_z` wrappers are outside this requested range.

## Unresolved Cross-Chunk References

- The completion of the `svhsubr` unsigned 32-bit and wider family begins immediately after line 5440, including `svhsubr_u32_z`, `svhsubr_n_u32_z`, and likely remaining unsigned `u64` forms.
- Types, casts, predicate conversion traits, duplication helpers, selection helpers, assertion macros, and `transmute_unchecked` are defined outside this generated chunk and must be resolved in surrounding modules.
- Later chunks likely continue additional SVE2 generated intrinsic families and may share the same wrapper conventions; this report should be merged with adjacent chunk reports before making file-level conclusions.
- The generation source under `crates/stdarch-gen-arm/spec/` is the authoritative source for API shape and should be consulted for any attempted fixes, but it is outside this source-line chunk.


### chunk_b0d912755d8b_0002 lines 5441-10211

# Chunk Research: chunk_b0d912755d8b_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 5441-10211

## Scope

This chunk is a generated Rust binding section for AArch64 SVE/SVE2 intrinsics. It begins in the middle of the `svhsubr_u32` halving-subtract-reversed family, then defines the complete `u64` tail of that family, a large block of unsafe non-temporal gather-load wrappers, pairwise floating/integer min/max and match wrappers, multiply-add/subtract lane and long variants, move-long aliases, and starts the `svmul_lane_*` multiply-lane family before the chunk ends.

All exported functions are annotated with `#[inline]`, `#[target_feature(enable = "sve,sve2")]`, `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`, and `#[cfg_attr(test, assert_instr(...))]` with the expected instruction mnemonic.

## APIs Covered

- Halving subtract reversed:
  - `svhsubr_u32_z`, `svhsubr_n_u32_z`
  - `svhsubr_u64_m`, `svhsubr_n_u64_m`, `svhsubr_u64_x`, `svhsubr_n_u64_x`, `svhsubr_u64_z`, `svhsubr_n_u64_z`
- Non-temporal unextended gather loads:
  - `svldnt1_gather_{s64,u64}index_{f64,s64,u64}`
  - `svldnt1_gather_{s64,u32,u64}offset_{f32,f64,s32,s64,u32,u64}`
  - `svldnt1_gather_{u32,u64}base_{f32,s32,u32,f64,s64,u64}`
  - `svldnt1_gather_{u32,u64}base_index_*`
  - `svldnt1_gather_{u32,u64}base_offset_*`
- Non-temporal sign-extending gather loads:
  - `svldnt1sb_*`, `svldnt1sh_*`, and `svldnt1sw_*` families for offset, base, and index forms, returning signed or unsigned widened vectors.
- Non-temporal zero-extending gather loads:
  - `svldnt1ub_*`, `svldnt1uh_*`, and `svldnt1uw_*` families for offset, base, and index forms, returning signed or unsigned widened vectors.
- Floating exponent classification:
  - `svlogb_f32_m`, `svlogb_f32_x`, `svlogb_f32_z`
  - `svlogb_f64_m`, `svlogb_f64_x`, `svlogb_f64_z`
- Predicate match:
  - `svmatch_s8`, `svmatch_s16`, `svmatch_u8`, `svmatch_u16`
- Pairwise max/min operations:
  - `svmaxnmp_f32/f64_{m,x}`
  - `svmaxp_f32/f64_{m,x}`, `svmaxp_s8/s16/s32/s64_{m,x}`, `svmaxp_u8/u16/u32/u64_{m,x}`
  - `svminnmp_f32/f64_{m,x}`
  - `svminp_f32/f64_{m,x}`, `svminp_s8/s16/s32/s64_{m,x}`, `svminp_u8/u16/u32/u64_{m,x}`
- Lane multiply-add/subtract operations:
  - `svmla_lane_s16/s32/s64/u16/u32/u64`
  - `svmls_lane_s16/s32/s64/u16/u32/u64`
- Long multiply-add/subtract operations:
  - Bottom variants: `svmlalb_lane_*`, `svmlalb_*`, `svmlalb_n_*`, `svmlslb_lane_*`, `svmlslb_*`, `svmlslb_n_*`
  - Top variants: `svmlalt_lane_*`, `svmlalt_*`, `svmlalt_n_*`, `svmlslt_lane_*`, `svmlslt_*`, `svmlslt_n_*`
- Move-long aliases:
  - `svmovlb_s16/s32/s64/u16/u32/u64`
  - `svmovlt_s16/s32/s64/u16/u32/u64`
- Multiply-lane family start:
  - `svmul_lane_f32`, `svmul_lane_f64`, and the start of `svmul_lane_s16`

## Control Flow

The control flow is deliberately flat and generated:

- Direct intrinsic shims declare a local `unsafe extern "unadjusted"` function with a target-specific `link_name` such as `llvm.aarch64.sve.ldnt1.gather.index.nxv2f64`, then immediately call it inside an `unsafe` block.
- Type alias wrappers forward to a canonical signed implementation, using `.as_signed()` or `.as_unsigned()` to reinterpret SVE vector wrappers without changing lane bits.
- Scalar immediate wrappers use `svdup_n_*` to splat a scalar argument into a vector before delegating to the vector form.
- `_x` predication forms generally delegate to the `_m` form with the original operands, while `_z` forms supply zeroed inactive lanes with `svdup_n_*` or `svsel_*`.
- Gather base forms without explicit offset delegate to their `_base_offset_*` counterpart with offset `0`.
- Gather base index forms convert element index to byte offset with `index.unchecked_shl(1)`, `unchecked_shl(2)`, or `unchecked_shl(3)` depending on element size.
- Sign- and zero-extending loads call narrower LLVM load intrinsics returning `nxv*i8`, `nxv*i16`, or `nxv*i32`, then widen through `crate::intrinsics::simd::simd_cast`.
- Pairwise `_x` max/min wrappers are simple aliases to `_m`; there are no `_z` forms in this visible range.
- Lane functions use const generic `IMM_INDEX`, enforce legal lane ranges with `static_assert_range!`, and pass the immediate through to the LLVM intrinsic.
- `svmovlb_*` and `svmovlt_*` are aliases implemented through `svshllb_n_*::<0>` and `svshllt_n_*::<0>` respectively, so their real lowering depends on shift-long functions elsewhere in the file.

## State and Side Effects

This chunk defines no mutable Rust state, static data, global initialization, loops, or branches. Most functions are pure vector operations from Rust's perspective except the unsafe non-temporal gather-load wrappers, which read memory at addresses derived from active predicate lanes. The gather APIs are the only visible operations with external side effects: they dereference lane-specific addresses and rely on the caller to uphold pointer/provenance/alignment/addressability and non-temporal memory-ordering requirements.

The const-generic lane APIs add compile-time state through `IMM_INDEX`, but no runtime state. Predicate values control active/inactive lanes, not control-flow branching in Rust code.

## Dependencies

Visible dependencies include:

- SVE vector and predicate wrapper types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint*_t`, `svuint*_t`, and `svfloat*_t`.
- Narrow scalable vector carrier types such as `nxv2i8`, `nxv2i16`, `nxv2i32`, `nxv4i8`, `nxv4i16`, `nxv2u8`, `nxv2u16`, and `nxv2u32`.
- Conversion helpers and methods: `.sve_into()`, `.as_signed()`, `.as_unsigned()`, `base.as_signed()`, and `transmute_unchecked`.
- Vector splat/select helpers: `svdup_n_*` and `svsel_*`.
- Shift-long helpers referenced by move-long aliases: `svshllb_n_*` and `svshllt_n_*`.
- Compile-time validation macro `static_assert_range!`.
- `crate::intrinsics::simd::simd_cast` for sign/zero extension after narrow LLVM loads.
- LLVM AArch64 SVE intrinsics named through `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`.
- Test-time instruction assertions from `#[cfg_attr(test, assert_instr(...))]`.

## Risks and Correctness Notes

- The gather-load functions are unsafe for good reason: each active lane can dereference a distinct address. Incorrect base pointers, indices, offsets, exposed-provenance base values, or inactive-lane assumptions can cause undefined behavior or memory-ordering bugs.
- Non-temporal load documentation is repeated across the chunk and notes that explicit barriers may be required. These wrappers do not enforce barriers.
- Base-address gather forms accept integer vector addresses and explicitly lack provenance. This is a high-risk API surface compared with pointer-plus-index forms.
- `index.unchecked_shl(...)` assumes the generator supplies a shift count that is always valid. It is valid for fixed constants 1, 2, and 3 here, but it also means overflow/wrap behavior follows the intrinsic contract rather than checked Rust indexing semantics.
- Many unsigned wrappers call signed LLVM intrinsic declarations and reinterpret lanes back to unsigned. That is expected for bit-identical vector operations, but any generator mismatch in signedness, lane width, or predicate granularity would silently affect ABI/lowering.
- Predicate width conversions are easy to get wrong in generated code. This chunk uses raw `svbool_t` for 8-bit lanes, `svbool8_t` for 16-bit lanes, `svbool4_t` for 32-bit lanes, and `svbool2_t` for 64-bit lanes.
- `svlogb_*_x` uses `transmute_unchecked(op)` as inactive data for integer output lanes. This depends on SVE float/int vector representations matching for inactive lane pass-through semantics.
- Lane immediate ranges vary by element width (`0..=7`, `0..=3`, `0..=1`). The const assertions are the main guard against invalid LLVM immediate operands.
- The chunk boundary cuts through generated families. Reviewers should avoid treating this report as complete coverage for all `svhsubr_*` or `svmul_lane_*` variants.

## Unresolved Cross-Chunk References

- Lines before 5441 contain the start of the `svhsubr_u32` family, including at least `svhsubr_u32_m`, `svhsubr_n_u32_m`, `svhsubr_u32_x`, and `svhsubr_n_u32_x`; this chunk only sees their use by the `_z` forms.
- The file-level definitions/imports for SVE vector wrapper types, `nxv*` vector aliases, conversion traits, `static_assert_range!`, and `transmute_unchecked` are outside this chunk.
- The `svshllb_n_*` and `svshllt_n_*` shift-long functions used by `svmovlb_*` and `svmovlt_*` are not visible in this range.
- The `svmul_lane_s16` function begins near the chunk end and later `svmul_lane_s32/s64/u*` variants continue after line 10211.
- Any generator templates or scripts that produce this repetitive structure are not in this chunk, so this report cannot verify whether omissions in the visible variant matrix are intentional or generated elsewhere.


### chunk_1677ce844622_0003 lines 10212-15880

# Chunk Research: chunk_1677ce844622_0003

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 10212-15880

## Scope

This chunk is part of the generated AArch64 SVE2 intrinsic wrapper table. It starts inside the previously opened `svmul_lane_s16` definition: lines 10212-10214 close that function by calling `_svmul_lane_s16(op1, op2, IMM_INDEX)`. It then defines 468 public wrapper functions from `svmul_lane_s32` through `svqsubr_s16_z`, and ends on attributes for `svqsubr_n_s16_z`; that function body begins after this chunk.

All complete APIs in this range are `#[inline]`, `#[target_feature(enable = "sve,sve2")]` except SVE2 AES polynomial long multiply pair/long wrappers, which require `#[target_feature(enable = "sve,sve2,sve2-aes")]`. Every public wrapper is gated by `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]` and uses `#[cfg_attr(test, assert_instr(...))]` to bind expected instruction selection in tests.

## API Families

- Multiply lane: `svmul_lane_s32/s64/u16/u32/u64`; `svmul_lane_s16` is only closed in this chunk. Signed variants bind directly to `llvm.aarch64.sve.mul.lane.*`; unsigned variants reinterpret inputs through `as_signed()` and return through `as_unsigned()`.
- Multiply long bottom/top: `svmullb_*`, `svmullt_*`, including lane, vector, `_n_`, signed, and unsigned variants. Signed bottom/top wrappers map to `smullb/smullt`; unsigned wrappers map to `umullb/umullt` or call the signed wrapper via reinterpretation depending on variant.
- Bitwise select and matching: `svnbsl_*` for signed/unsigned integer widths, including `_n_` scalar forms; `svnmatch_s8/s16/u8/u16` returning `svbool_t`.
- Polynomial multiply: `svpmul_u8` and `_n_` scalar form; polynomial long bottom/top pair and long forms `svpmullb_*` and `svpmullt_*`, all requiring `sve2-aes`. The long non-pair u16/u64 forms use `crate::intrinsics::transmute_unchecked` on pair results.
- Saturating unary operations: `svqabs_s{8,16,32,64}_{m,x,z}` and `svqneg_s{8,16,32,64}_{m,x,z}`.
- Saturating arithmetic: signed and unsigned `svqadd_*`, `svqsub_*`, and signed `svqsubr_*` variants in `_m`, `_x`, `_z`, and scalar `_n_` forms. The chunk includes `svqsubr_s8` and `svqsubr_s16` variants, but the next chunk continues `svqsubr_n_s16_z` and wider widths.
- Saturating complex arithmetic: `svqcadd_*` with rotate immediate `IMM_ROT90`; `svqrdcmlah_*` vector and lane forms with rotation immediates.
- Saturating doubling multiply families: `svqdmlalb`, `svqdmlalbt`, `svqdmlalt`, `svqdmlslb`, `svqdmlslbt`, `svqdmlslt`, `svqdmulh`, `svqdmullb`, `svqdmullt`, `svqrdmlah`, `svqrdmlsh`, and `svqrdmulh`, with lane/vector/scalar forms where supported.
- Saturating shift families: `svqrshl_*` signed/unsigned, `svqrshrnb/nt`, `svqrshrunb/nt`, `svqshl_*` signed/unsigned, `svqshlu_*`, `svqshrnb/nt`, and `svqshrunb/nt`, including immediate-narrow forms with const-generic `IMM2`.

## Control Flow

The wrappers are straight-line generated glue. Direct intrinsic wrappers declare an `unsafe extern "unadjusted"` function with an LLVM `link_name`, then immediately call it inside a small `unsafe` block. There is no runtime branching, looping, heap allocation, or local mutable state.

The main control-flow patterns are:

- `_n_` scalar overloads duplicate scalar operands with `svdup_n_*` and delegate to the corresponding vector overload.
- Unsigned overloads often reinterpret unsigned vectors with `.as_signed()` to call LLVM intrinsics that use signed Rust vector ABI types, then convert the result back with `.as_unsigned()`.
- Predicate `_m` overloads call the intrinsic with the supplied predicate; for element widths above 8 bits they convert `svbool_t` to `svbool8_t`, `svbool4_t`, or `svbool2_t` with `.sve_into()`.
- Predicate `_x` overloads generally delegate to `_m` unchanged. For unary `svqabs`/`svqneg`, `_x` passes the operand as the inactive value.
- Predicate `_z` overloads synthesize zeroing behavior by selecting `op1` under `pg` and zero otherwise using `svsel_*` plus `svdup_n_*(0)`, then delegate to `_m`; unary `_z` forms pass a zero inactive vector.
- Lane and immediate forms validate const generics with `static_assert_range!` before passing the immediate to LLVM.

## State And Invariants

There is no persistent state in this chunk. Correctness depends on compile-time invariants:

- Lane immediates use width-specific ranges: 16-bit lanes usually `0..=7`, 32-bit lanes `0..=3`, and 64-bit lanes `0..=1`; widening lane operations from 16-bit to 32-bit use `0..=7`, from 32-bit to 64-bit use `0..=3`.
- Narrow shift immediates use source-width bounds: `1..=8`, `1..=16`, or `1..=32` for 16/32/64-bit source vectors.
- `svqshlu_n_*` uses left-shift immediate ranges starting at zero: `0..=7`, `0..=15`, `0..=31`, `0..=63`.
- Predicate representation must match element width when binding to LLVM (`svbool_t` for 8-bit lanes, narrower predicate vector types for wider lanes).
- Public functions require callers to execute on targets where the declared `target_feature` set is available.

## Dependencies

This generated code depends on type aliases and helper methods defined elsewhere in `core_arch` for `svint*_t`, `svuint*_t`, `svbool_t`, `svbool{2,4,8}_t`, `.as_signed()`, `.as_unsigned()`, and `.sve_into()`. It also depends on helper intrinsics/wrappers such as `svdup_n_*` and `svsel_*`, which are defined in other parts of the same generated module or adjacent chunks.

The direct backend dependency is LLVM's AArch64 SVE intrinsic namespace, including `llvm.aarch64.sve.*` entries for `mul.lane`, `smullb/t`, `umullb/t`, `nbsl`, `nmatch`, `pmul`, `pmullb/t.pair`, `sqabs`, `sqadd`, `uqadd`, `sqcadd`, `sqdmlal*`, `sqdmlsl*`, `sqdmulh`, `sqdmull*`, `sqneg`, `sqrdcmlah`, `sqrdmlah`, `sqrdmlsh`, `sqrdmulh`, `sqrshl`, `uqrshl`, `sqrshr*`, `uqrshr*`, `sqrshrun*`, `sqshl`, `uqshl`, `sqshlu`, `sqshr*`, `uqshr*`, `sqshrun*`, `sqsub`, `uqsub`, and `sqsubr`.

Macros/attributes referenced here include `static_assert_range!`, `assert_instr`, `target_feature`, `cfg_attr`, and the unstable `stdarch_aarch64_sve` feature gate.

## Risks

- Generated ABI signatures must exactly match LLVM intrinsic signatures. A wrong vector width, predicate width, or return type would compile into incorrect calls or fail during codegen.
- Unsigned wrappers intentionally call signed-typed externs and reinterpret results. This is expected for many LLVM SVE integer intrinsics, but it is sensitive to type layout invariants in the surrounding SVE vector definitions.
- `transmute_unchecked` in polynomial long non-pair wrappers relies on pair-result bit layout matching the wider return vector type; the safety argument is not local to this chunk.
- `_z` forms rely on `svsel_*` to zero inactive lanes before invoking `_m`. If a backend intrinsic's inactive-lane semantics differ from the expected ACLE model, the wrapper-level masking is the only visible guard.
- Const generic bounds are enforced by `static_assert_range!`; any bug in that macro would affect all immediate and lane wrappers.
- Test attributes sometimes include `not(target_env = "msvc")` for top/bottom multiply-long cases, so instruction assertion coverage is platform-conditional.

## Unresolved Cross-Chunk References

- `svmul_lane_s16` begins before this chunk and is only closed at lines 10212-10214.
- `svqsubr_n_s16_z` has documentation and attributes in this chunk at lines 15876-15880, but its `pub fn` signature and body begin after line 15880.
- Wider `svqsubr` variants, starting with `svqsubr_s32_m`, continue after this chunk.
- Definitions for `svdup_n_*`, `svsel_*`, vector/predicate types, conversion helpers, and `static_assert_range!` are outside this chunk.


### chunk_b7f221f49f60_0004 lines 15881-20922

# Chunk Research: chunk_b7f221f49f60_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 15881-20922

## Scope

This chunk is part of the generated Rust `core_arch` AArch64 SVE2 intrinsic wrapper table. The file header outside this range marks the file as generated from `crates/stdarch-gen-arm/spec/`, so this slice should be treated as generated API surface rather than hand-authored algorithm code.

The requested range contains 398 public functions: 333 safe intrinsic wrappers and 65 `pub unsafe fn` non-temporal scatter-store wrappers. It starts inside the `svqsubr_n_s16_z` wrapper whose documentation and attributes begin before line 15881, and it ends inside the `svstnt1*` scatter-by-vector-base family, before the remaining `svstnt1w_scatter_u64base_s64` and unsigned `u64base` wrappers that follow.

## APIs

All visible APIs are AArch64 SVE/SVE2 Rust intrinsic wrappers annotated with:

- `#[inline]`
- `#[target_feature(enable = "sve,sve2")]`
- `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`
- `#[cfg_attr(test, assert_instr(...))]` instruction checks

Major safe arithmetic, bit, narrowing, and estimate families in this chunk:

- `svqsubr_*`: saturating reversed subtract wrappers. The chunk includes the tail of signed `s16`, signed `s32`/`s64`, and unsigned `u8`/`u16`/`u32`/`u64` variants with `_m`, `_x`, `_z`, and scalar `_n_` forms.
- `svqxtnb_*`, `svqxtnt_*`, `svqxtunb_*`, `svqxtunt_*`: saturating narrow extract bottom/top and signed-to-unsigned narrow conversions for signed and unsigned lane widths.
- `svraddhnb_*`, `svraddhnt_*`, `svrsubhnb_*`, `svrsubhnt_*`: rounding add/subtract narrow high-part bottom/top operations, including scalar `_n_` convenience wrappers.
- `svrax1_s64` and `svrax1_u64`: rotate-left-by-one XOR operations.
- `svrecpe_u32_*` and `svrsqrte_u32_*`: reciprocal and reciprocal-square-root estimate wrappers with `_m`, `_x`, and `_z` predication forms.
- `svrhadd_*`: signed and unsigned rounding halving add for 8/16/32/64-bit lanes, with predicate and scalar forms.
- `svrshl_*`: signed and unsigned rounding shift-left by vector shift counts. Unsigned vector data uses signed shift-count vectors.
- `svrshr_n_*`, `svrshrnb_n_*`, `svrshrnt_n_*`: immediate rounding shift-right and rounding shift-right narrow bottom/top.
- `svrsra_n_*`, `svsra_n_*`: immediate rounding/non-rounding shift-right-and-accumulate.
- `svsbclb_*`, `svsbclt_*`: subtract with carry/borrow long bottom/top, with scalar `_n_` forms for 32/64-bit unsigned lanes.
- `svshllb_n_*`, `svshllt_n_*`: immediate shift-left long bottom/top for signed and unsigned narrow inputs.
- `svshrnb_n_*`, `svshrnt_n_*`: immediate shift-right narrow bottom/top.
- `svsli_n_*` and `svsri_n_*`: shift-left/right insert operations.
- `svsm4e_u32` and `svsm4ekey_u32`: SM4 crypto round/key-schedule primitives.
- `svsqadd_*`: saturating add of signed addend into unsigned accumulator, for `u8`/`u16`/`u32`/`u64` lanes with `_m`, `_x`, `_z`, and `_n_` forms.

The unsafe store APIs cover non-temporal scatter stores:

- Non-truncating `svstnt1_scatter_*` forms for `f32`, `f64`, `s32`, `s64`, `u32`, and `u64`, using pointer base plus signed/unsigned index or offset vectors, vector bases, vector bases plus index, and vector bases plus scalar byte offset.
- Truncating `svstnt1b_scatter_*`, `svstnt1h_scatter_*`, and `svstnt1w_scatter_*` forms that store low 8, 16, or 32 bits from wider `s32`/`u32` or `s64`/`u64` data.
- Zero-offset vector-base convenience wrappers at the end of the chunk delegate to the corresponding `_base_offset_` functions with `offset = 0`.

## Control Flow

The chunk has no loops, branches, trait dispatch, or local mutable control state. Each function is a thin wrapper following one of a few generated patterns:

- Direct LLVM intrinsic call through an `unsafe extern "unadjusted"` declaration with an `llvm.aarch64.sve.*` `link_name`.
- Scalar `_n_` wrapper duplicates the scalar with `svdup_n_*` and calls the vector form.
- `_x` predication wrapper usually aliases `_m`, preserving inactive lanes according to the target intrinsic convention.
- `_z` predication wrapper uses `svsel_*` with a zero vector before calling `_m`, so inactive lanes are zeroed before the operation.
- Unsigned wrappers often reinterpret inputs or outputs through `.as_signed()` and `.as_unsigned()` because the LLVM intrinsic signature is signed-vector typed.
- Narrow/truncating store wrappers cast wide data vectors to smaller `nxv*i*` vector types with `crate::intrinsics::simd::simd_cast` before calling the LLVM store intrinsic.

Immediate forms have const generic immediate parameters such as `IMM2` and `IMM3`. They call `static_assert_range!` before passing the const value to the LLVM intrinsic; examples include `svrshr_n_*`, `svrshrnb_n_*`, `svshllb_n_*`, `svshrnb_n_*`, `svsli_n_*`, `svsra_n_*`, and `svsri_n_*`.

## State And Data Effects

Safe arithmetic and bit-manipulation wrappers are stateless from Rust's perspective. Their effects are the returned scalable vector values produced by target SVE/SVE2 instructions. They do not mutate local or global Rust state.

Predicate values are converted to lane-width-specific predicate types with `pg.sve_into()` where the LLVM intrinsic expects `svbool2_t`, `svbool4_t`, or `svbool8_t`; byte-lane operations can pass `svbool_t` directly. Unsigned vector values are commonly reinterpreted as signed vectors for the intrinsic ABI and then reinterpreted back.

The `svstnt1*` scatter-store wrappers have externally visible memory effects and are `unsafe`. Their docs list the visible safety obligations: per-active-lane `pointer::offset` requirements, dereference/access validity for each active lane, missing provenance for integer vector bases, and non-temporal memory-ordering constraints that may require explicit barriers. These functions return `()` and perform stores only for lanes enabled by `pg`.

## Dependencies

This chunk depends on definitions imported from `super::*`, including SVE vector aliases (`svint8_t`, `svuint64_t`, `svfloat32_t`, `svbool_t`, lane-specific predicate aliases, and `nxv*i*` truncation vector aliases), conversion helpers such as `.sve_into()`, `.as_signed()`, `.as_unsigned()`, and pointer `.as_signed()` methods, plus helper intrinsics like `svdup_n_*` and `svsel_*`.

External compiler dependencies are the linked LLVM AArch64 SVE intrinsics named in local `unsafe extern "unadjusted"` blocks, including `sqsubr`, `uqsubr`, `sqxtn*`, `uqxtn*`, `sqxtun*`, `raddhn*`, `rsubhn*`, `srhadd`/`urhadd`, `srshl`/`urshl`, `srshr`/`urshr`, `srsra`/`ursra`, `ssra`/`usra`, `sli`, `sri`, `sm4e`, `sm4ekey`, `usqadd`, and `stnt1.scatter*`.

Test-only dependencies come from `stdarch_test::assert_instr`, which checks expected instruction mnemonics such as `sqsubr`, `uqsubr`, `raddhnb`, `srshr`, `sm4e`, `usqadd`, `stnt1b`, `stnt1h`, `stnt1w`, and `stnt1d`.

## Risks And Invariants

- Because this is generated public API, manual edits are high risk. The Rust function name, lane type, predicate type, documentation link, `assert_instr` mnemonic, and LLVM `link_name` must stay synchronized.
- The chunk begins on an attribute line for `svqsubr_n_s16_z`; its documentation and earlier signed `s8`/`s16` forms are outside the range. Any complete `svqsubr` family analysis must merge with the prior chunk.
- The chunk ends in the middle of the vector-base truncating non-temporal store family. Later `u64base_s64` and `u64base_u64` zero-offset wrappers are outside this range.
- `_m`, `_x`, and `_z` wrappers encode different inactive-lane semantics. Accidentally routing a `_z` wrapper directly to `_m`, or omitting the `svsel_*` zeroing step, would be a behavioral bug even if the instruction mnemonic still matches.
- Immediate wrappers rely on correct `static_assert_range!` bounds. Off-by-one ranges would either reject valid architecture immediates or allow invalid constants to reach LLVM.
- Unsigned wrappers rely on bit-preserving signed/unsigned reinterprets. These are intended ABI shims, but using value-changing casts instead would corrupt results.
- Unsafe scatter stores have provenance and memory-ordering risks beyond normal vector arithmetic. Integer vector base forms explicitly lack pointer provenance, and non-temporal stores can require explicit barriers in caller code.
- Truncating scatter stores depend on `simd_cast` producing the intended low-width data vector before storage. The API docs promise truncation to 8/16/32 bits, so any change in cast semantics or vector alias type would be critical.

## Unresolved Cross-Chunk References

- Prior chunk: full `svqsubr_s16_z` context and the earlier signed `s8`/`s16` `svqsubr` family members.
- Next chunk: remainder of `svstnt1b/h/w_scatter_u64base_*` zero-offset wrappers and the next intrinsic family after the non-temporal scatter-store block.
- File-level generator/spec context: exact generation rules live under `crates/stdarch-gen-arm/spec/`, outside this source file and outside the requested range.
- Shared SVE type aliases, conversion traits, `static_assert_range!`, `svdup_n_*`, `svsel_*`, and `nxv*i*` aliases are imported from neighboring modules via `super::*` or crate-level intrinsic modules rather than defined here.


### chunk_81caa992fbc9_0005 lines 20923-23881

# Chunk Research: chunk_81caa992fbc9_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve2/generated.rs`
Line range: 20923-23881

## Scope

This chunk covers a generated section of Rust `core_arch` AArch64 SVE2 intrinsics. It begins with the closing brace of a preceding function, then defines public wrappers for non-temporal scatter stores, subtract/narrow/long/wide arithmetic, table lookup, unpack/extend, saturating add, predicate-generating while comparisons, read/write conflict predicates, and bitwise XOR-and-rotate.

All exported functions are `#[inline]`, require `#[target_feature(enable = "sve,sve2")]`, and are gated by `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most direct wrappers declare an `unsafe extern "unadjusted"` LLVM intrinsic with `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, then call it from a small Rust wrapper. Test-only `#[cfg_attr(test, assert_instr(...))]` annotations encode expected instruction mnemonics.

## APIs Defined In This Chunk

### Non-Temporal Scatter Stores

Lines 20935-21270 expose `svstnt1*` scatter wrappers for truncating non-temporal stores:

- `svstnt1w_scatter_u64base_s64`, `svstnt1b_scatter_u64base_u64`, `svstnt1h_scatter_u64base_u64`, and `svstnt1w_scatter_u64base_u64` are zero-offset convenience wrappers that call corresponding `_offset_` APIs defined outside this chunk.
- `svstnt1h_scatter_s64index_s64` and `svstnt1w_scatter_s64index_s64` are direct intrinsic bindings to `llvm.aarch64.sve.stnt1.scatter.index.nxv2i16` and `llvm.aarch64.sve.stnt1.scatter.index.nxv2i32`. They cast 64-bit data down to halfword/word vector element types with `crate::intrinsics::simd::simd_cast`, convert predicates with `pg.sve_into()`, and dereference lane-selected addresses.
- Unsigned and unsigned-index variants reuse the signed-index direct wrappers through `as_signed()` on bases, indices, and data.
- `_u32base_index_*` and `_u64base_index_*` wrappers convert element indexes to byte offsets using `index.unchecked_shl(1)` for halfword stores and `index.unchecked_shl(2)` for word stores, then call `_offset_` APIs defined earlier.

These functions are `pub unsafe fn` because they perform memory stores. Their docs require valid per-active-lane address calculations, dereferenceable target memory, provenance awareness for vector base-address forms, and non-temporal memory-ordering care.

### Subtract Narrow, Long, And Wide

Lines 21278-22187 define subtract families across signed and unsigned integer vector widths:

- `svsubhnb_*` and `svsubhnt_*` subtract same-width inputs and narrow the high part into bottom or top halves. Signed base forms bind to `llvm.aarch64.sve.subhnb.*` and `llvm.aarch64.sve.subhnt.*`; unsigned forms generally reinterpret through signed wrappers and return `as_unsigned()`.
- `svsublb_*`, `svsublt_*`, `svsublbt_*`, and `svsubltb_*` subtract narrower inputs and widen results. Signed direct forms bind to `ssubl*` LLVM intrinsics; unsigned bottom/top forms bind to `usubl*` intrinsics while using signed ABI vector types internally. `svsublbt_*` and `svsubltb_*` are signed-only in this visible range.
- `svsubwb_*` and `svsubwt_*` subtract a narrow bottom/top half from a wide accumulator. Signed forms bind to `ssubw*`; unsigned forms bind to `usubw*` and reinterpret signed ABI arguments/results.
- Every `_n_` scalar variant duplicates the scalar into an SVE vector with `svdup_n_*`, then delegates to the vector form.

These are safe Rust functions. Their internal `unsafe` is limited to calling compiler intrinsics and using vector reinterpretation helpers.

### Table Lookup And Extend

Lines 22196-22668 define table and unpack/extend wrappers:

- `svtbl2_f32`, `svtbl2_f64`, `svtbl2_s8`, `svtbl2_s16`, `svtbl2_s32`, and `svtbl2_s64` split a two-vector table with `svget2_*::<0>` and `svget2_*::<1>`, cast unsigned indices to signed, and bind to `llvm.aarch64.sve.tbl2.*`.
- `svtbl2_u8`, `svtbl2_u16`, `svtbl2_u32`, and `svtbl2_u64` delegate to signed table lookups using `data.as_signed()` and convert results back to unsigned.
- `svtbx_*` wraps single-vector table lookup with fallback/merging. Float and signed integer forms bind to `llvm.aarch64.sve.tbx.*`; unsigned forms delegate through signed wrappers.
- `svunpkhi_b` and `svunpklo_b` unpack predicate halves via `llvm.aarch64.sve.punpkhi.nxv16i1` and `punpklo`, converting narrow predicate return types back to `svbool_t` with `sve_into()`.
- `svunpkhi_s*`/`svunpklo_s*` sign-extend high/low halves via `sunpk*`; `svunpkhi_u*`/`svunpklo_u*` zero-extend via `uunpk*` and reinterpret signed ABI return types as unsigned.

### Saturating Add With Unsigned Addend

Lines 22684-22907 define `svuqadd_s{8,16,32,64}_{m,x,z}` and scalar `_n_` variants. The direct `_m` forms bind to `llvm.aarch64.sve.suqadd.*`, taking a signed accumulator and unsigned addend. For 16/32/64-bit lanes, predicates are narrowed with `pg.sve_into()` to `svbool8_t`, `svbool4_t`, or `svbool2_t`.

The `_x` forms are aliases to `_m` in this generated layer. The `_z` forms zero inactive lanes in `op1` first with `svsel_s*` and `svdup_n_s*(0)`, then call `_m`. Scalar `_n_` forms use `svdup_n_u*`.

### While Predicates

Lines 22916-23420 define scalar compare predicate generators:

- `svwhilege_b{8,16,32,64}_s32` and `_s64` bind to signed `llvm.aarch64.sve.whilege.*` intrinsics.
- `svwhilege_b{8,16,32,64}_u32` and `_u64` bind to unsigned/higher-or-same `llvm.aarch64.sve.whilehs.*` intrinsics, passing operands through `as_signed()` because the LLVM signatures use signed integer types.
- `svwhilegt_b{8,16,32,64}_s32` and `_s64` bind to signed `llvm.aarch64.sve.whilegt.*`.
- `svwhilegt_b{8,16,32,64}_u32` and `_u64` bind to unsigned/higher-than `llvm.aarch64.sve.whilehi.*`.

The `b8` variants return full `svbool_t` directly. Wider predicate granularities return `svbool8_t`, `svbool4_t`, or `svbool2_t` from LLVM and convert to `svbool_t` with `sve_into()`.

### Read/Write Conflict Predicates

Lines 23425-23783 define generic private helpers plus public typed wrappers:

- `svwhilerw_8ptr`, `_16ptr`, `_32ptr`, and `_64ptr` cast typed pointers to `*const crate::ffi::c_void`, call `llvm.aarch64.sve.whilerw.{b,h,s,d}.nxv*i1.p0`, and normalize predicate widths with `sve_into()` where needed.
- `svwhilerw_f32`, `svwhilerw_f64`, `svwhilerw_s8`, `svwhilerw_s16`, `svwhilerw_s32`, `svwhilerw_s64`, `svwhilerw_u8`, `svwhilerw_u16`, `svwhilerw_u32`, and `svwhilerw_u64` dispatch to the helper matching element width.
- `svwhilewr_8ptr`, `_16ptr`, `_32ptr`, and `_64ptr` mirror that pattern for `llvm.aarch64.sve.whilewr.*`.
- `svwhilewr_f32`, `svwhilewr_f64`, signed integer wrappers, and unsigned integer wrappers dispatch by element width.

These public functions are `pub unsafe fn` because their docs require `pointer::byte_offset_from` safety constraints for at least `op1` and `op2`.

### XOR And Rotate

Lines 23792-23880 define `svxar_n_s{8,16,32,64}` and `svxar_n_u{8,16,32,64}`. The signed forms bind to `llvm.aarch64.sve.xar.nxv*i*`, accept a const immediate `IMM3`, and enforce lane-width-specific ranges with `static_assert_range!`: `1..=8`, `1..=16`, `1..=32`, or `1..=64`. Unsigned forms repeat the range assertion and delegate through signed forms with `as_signed()`/`as_unsigned()`.

## Control Flow

The control flow is intentionally shallow and generated:

- Direct intrinsic wrappers declare a local extern function, then immediately call it.
- Scalar `_n_` variants duplicate the scalar into a vector and tail-call the vector variant.
- Unsigned variants frequently reinterpret operands/results and tail-call signed variants or signed-ABI LLVM declarations.
- Predicate-width-sensitive functions convert between `svbool_t` and width-specific predicate vector types with `sve_into()`.
- Zeroing predicate forms, such as `svuqadd_*_z`, build a zeroed inactive-lane operand with `svsel_*` before delegating.
- Scatter index forms either directly call LLVM scatter intrinsics or translate indexes to byte offsets before calling out-of-chunk offset forms.

There are no loops, persistent branches, heap allocations, or local mutable state in this chunk. The only visible generic dispatch is the pointer helper pattern for `whilerw`/`whilewr`, where public typed wrappers choose a private helper based on element width.

## State And Data Effects

Most APIs are pure vector computations from the Rust type-system perspective. They produce new SVE vectors or predicates and do not mutate Rust-visible local state.

The scatter-store APIs are the major side-effecting operations. They write truncated lane data to calculated memory addresses for active predicate lanes, and their behavior depends on pointer validity, lane activity, base/index arithmetic, and non-temporal memory rules.

The `svwhilerw_*` and `svwhilewr_*` APIs do not dereference in Rust code, but they compute conflict predicates from pointer relationships and rely on pointer distance semantics. The public API is unsafe because callers must uphold pointer offset constraints documented on each wrapper.

Const-immediate `svxar_n_*` wrappers have compile-time state constraints through `static_assert_range!`; invalid immediates are rejected at compile time rather than handled dynamically.

## Dependencies

This chunk depends on vector, predicate, and tuple types defined elsewhere in `core_arch`, including `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, signed/unsigned integer vector types, float vector types, and tuple vector types such as `svfloat32x2_t` and `svint8x2_t`.

It also depends on helper APIs and traits/macros outside this range:

- Reinterpretation helpers: `as_signed()`, `as_unsigned()`, pointer `as_signed()`, and `sve_into()`.
- Duplication/select/extraction helpers: `svdup_n_*`, `svsel_*`, and `svget2_*`.
- Compile-time immediate validation: `static_assert_range!`.
- Lower-level SIMD casting: `crate::intrinsics::simd::simd_cast`.
- FFI type `crate::ffi::c_void`.
- Earlier generated store-offset APIs such as `svstnt1w_scatter_u64base_offset_s64`, `svstnt1b_scatter_u64base_offset_u64`, `svstnt1h_scatter_u32base_offset_*`, and related variants.
- LLVM AArch64 SVE/SVE2 intrinsic names referenced by `link_name`, including `stnt1.scatter.index`, `subhnb`, `subhnt`, `ssubl*`, `usubl*`, `ssubw*`, `usubw*`, `tbl2`, `tbx`, `punpk*`, `sunpk*`, `uunpk*`, `suqadd`, `whilege`, `whilehs`, `whilegt`, `whilehi`, `whilerw`, `whilewr`, and `xar`.

The surrounding crate supplies the stability attributes, target-feature behavior, and test-only `assert_instr` macro.

## Risks And Invariants

- The chunk starts with a lone closing brace at line 20923. The function it closes is outside this chunk and must be resolved by neighboring research if exact prior API boundaries matter.
- The store wrappers are unsafe for normal memory reasons plus SVE-specific lane predication. Inactive lanes must not be assumed to validate otherwise invalid addresses, and active-lane calculations must satisfy `pointer::offset` constraints.
- Base-vector scatter forms document missing provenance for `bases`. That makes these APIs sensitive to Rust pointer provenance rules and to codegen changes around exposed provenance.
- Non-temporal stores may require explicit barriers. The wrapper layer does not enforce ordering.
- `index.unchecked_shl(1)` and `index.unchecked_shl(2)` assume valid shift amounts and use wrapping bit-level scaling semantics from the intrinsic design. Callers/generators must preserve the intended element-to-byte scale.
- Many unsigned wrappers rely on signed ABI declarations and bit reinterpretation. Correctness depends on `as_signed()`/`as_unsigned()` preserving lane bits and LLVM intrinsic semantics being independent of Rust signedness except where distinct signed/unsigned LLVM intrinsics are selected.
- Predicate conversion must match element width. A wrong `svbool*_t` type would miscompile lane activity; this chunk consistently maps 8/16/32/64-bit element predicates to full/8/4/2 predicate vector types.
- `_x` forms of `svuqadd` delegate to `_m`, so they do not implement a distinct inactive-lane policy in this generated wrapper layer. Consumers must rely on the documented ACLE meaning and emitted instruction behavior.
- `svxar_n_*` immediate bounds are strict and lane-width-dependent. Any generator change must keep `assert_instr(xar, IMM3 = 1)` tests and `static_assert_range!` in sync.
- Local extern blocks use `unsafe extern "unadjusted"`, making ABI shape tightly coupled to Rust compiler and LLVM intrinsic expectations.

## Unresolved Cross-Chunk References

- The preceding function ending at line 20923 is outside this chunk.
- The offset-based `svstnt1*_scatter_*_offset_*` functions called by convenience/index wrappers are defined before this range.
- Type definitions for all SVE vectors, predicates, and tuple vectors are outside this generated file slice or earlier in the module.
- Helper implementations for `as_signed`, `as_unsigned`, `sve_into`, `svdup_n_*`, `svsel_*`, `svget2_*`, `simd_cast`, and `static_assert_range!` are outside this chunk.
- The generated pattern likely continues after line 23881 with additional `svxar` or later alphabetic intrinsics, so this report does not describe the end of the source file.


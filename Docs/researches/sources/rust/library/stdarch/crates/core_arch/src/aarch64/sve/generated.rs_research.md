# Research: sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bca8304e3501_0001: lines 1-5580
- chunk_5392b772a940_0002: lines 5581-11248
- chunk_2cde51c97ce1_0003: lines 11249-16146
- chunk_61420b4026dc_0004: lines 16147-20009
- chunk_a7b3598d1453_0005: lines 20010-23921
- chunk_e4d5232b04f7_0006: lines 23922-29514
- chunk_77c68dc48003_0007: lines 29515-35073
- chunk_ff2087b2ab96_0008: lines 35074-40227
- chunk_30e6f40068c4_0009: lines 40228-44957

## Synthesized Findings

### chunk_bca8304e3501_0001 lines 1-5580

# Chunk Research: chunk_bca8304e3501_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`  
Line range: 1-5580

## Scope

This chunk is the opening slice of the generated Rust `core_arch` AArch64 SVE intrinsic bindings. It starts with the generated-file warning, test-only `assert_instr` import, module imports from `super::*` and `crate::core_arch::arch::aarch64::*`, then defines the first 527 public wrapper functions.

The covered API families run from `svabd_*` through the beginning of `svcmpgt_wide_*`. They include absolute difference/value, absolute floating compares, add and add reductions, vector address calculations, bitwise and/bic plus boolean break helpers, arithmetic shifts including immediate divide shifts, complex add/multiply-add helpers, conditional last-active extraction, count-leading-sign/zero helpers, equality/greater-or-equal/greater-than comparisons, and wide comparisons against 64-bit operands. The chunk ends inside the `svcmpgt_wide_u32` wrapper; its closing body and the remaining generated intrinsics are outside this range.

## APIs And Entry Points

- Every visible API is a `pub fn` intrinsic wrapper annotated with `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`.
- Test builds attach `#[cfg_attr(test, assert_instr(...))]` to check the expected emitted AArch64 SVE instruction mnemonic, such as `fabd`, `sabd`, `uabd`, `fabs`, `facge`, `fadd`, `add`, `fadda`, `faddv`, `adr`, `and`, `asr`, `asrd`, `bic`, `brka`, `fcadd`, `clasta`, `clastb`, `cls`, `clz`, `fcmla`, `fcmeq`, `cmpeq`, `fcmge`, `cmpge`, `cmphs`, `fcmgt`, `cmpgt`, and `cmphi`.
- The basic wrapper shape declares an `unsafe extern "unadjusted"` LLVM intrinsic with a target-specific `link_name`, then calls it in a small `unsafe` block.
- Public vector types include `svbool_t`, `svfloat32_t`, `svfloat64_t`, signed and unsigned integer vectors for 8/16/32/64-bit lanes, and scalar immediates or scalar reduction results where the Arm intrinsic requires them.
- Many APIs provide ACLE-style variants:
  - `_m` wrappers take a predicate and use merge/inactive semantics directly exposed by LLVM or by an explicit inactive argument.
  - `_x` wrappers generally delegate to `_m` with the original input as inactive/merged value.
  - `_z` wrappers use `svsel_*` with `svdup_n_*` zero values to zero inactive lanes before delegating.
  - `_n_*` wrappers duplicate scalar operands with `svdup_n_*` before delegating to vector forms.
- Const-generic immediate APIs in this range include `svasrd_n_*::<IMM2>`, `svcadd_*::<IMM_ROTATION>`, `svcmla_*::<IMM_ROTATION>`, and `svcmla_lane_f32::<IMM_INDEX, IMM_ROTATION>`. They validate legal immediate ranges with `static_assert!` or `static_assert_range!`.

## Control Flow

There is no complex runtime control flow. Each generated wrapper follows one of a few straight-line patterns:

1. Direct LLVM intrinsic wrappers convert the public predicate to LLVM's lane-width-specific internal predicate (`svbool2_t`, `svbool4_t`, `svbool8_t`, or `svbool_t`) using `pg.sve_into()`, call the linked LLVM intrinsic, and return its vector or scalar result.
2. Unsigned wrappers sometimes call an LLVM signed-vector signature after bit reinterpretation through `AsSigned`/`AsUnsigned`, because LLVM intrinsic names/signatures operate on integer bit patterns while Rust exposes signed and unsigned newtypes separately.
3. Alias or convenience wrappers delegate to a more primitive wrapper. Examples include unsigned `svadd_u*` delegating through signed `svadd_s*`, less-than absolute comparisons reversing operands and calling greater-than variants, `_n` forms duplicating scalar operands, and `_x`/`_z` forms reusing `_m` forms.
4. Predicate-returning compare wrappers call LLVM intrinsics returning internal predicate vectors and convert back to public `svbool_t`.
5. Immediate wrappers first enforce compile-time value restrictions, then pass the const value to the LLVM intrinsic. Invalid immediates are intended to fail at compile time rather than silently lowering to invalid machine code.

The visible code never loops, allocates, mutates global state, or performs data-dependent branching beyond compile-time assertions embedded in const-generic wrappers.

## State And Data Flow

- The chunk is stateless: it declares no structs, enums, modules, static mutable data, or persistent local state.
- Data enters through SVE vector newtypes, predicates, scalar immediates, or scalar initial values for reductions. Results are returned directly as SVE vectors, predicates, or scalar reduction outputs.
- Predicate state is transformed only to satisfy LLVM ABI requirements. Public `svbool_t` values are narrowed/widened to internal predicate vector widths matching the element lane count, then converted back for comparison results.
- Inactive-lane behavior is encoded by wrapper composition:
  - `_m` forms preserve or merge inactive lanes according to the intrinsic form.
  - `_z` forms explicitly select zero into inactive lanes before invoking the core operation.
  - `_x` forms generally do not create a separate inactive value and are implemented as aliases to the merge form.
- Scalar `_n` operands become full SVE vectors through `svdup_n_f32`, `svdup_n_f64`, `svdup_n_s*`, or `svdup_n_u*`. Those helpers are defined elsewhere in `generated.rs`, so this chunk depends on later or prior generated definitions depending on textual order and Rust item resolution.
- Reduction functions such as `svadda_*`, `svaddv_*`, and `svandv_*` collapse active lanes under a predicate and return Rust scalar integers or floats.
- Address-generation wrappers reinterpret unsigned bases as signed vectors for LLVM calls, then reinterpret the result back to unsigned vector types.

## Dependencies

- `super::*` supplies the SVE vector types, internal predicate types, conversion traits (`SveInto`, `AsSigned`, `AsUnsigned`), tuple/vector support, `static_assert!`, `static_assert_range!`, and helper intrinsics such as `svdup_n_*` and `svsel_*` that many wrappers use.
- `crate::core_arch::arch::aarch64::*` supplies AArch64 architecture support used by this generated module.
- LLVM AArch64 SVE intrinsic symbols are referenced through `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, for example `llvm.aarch64.sve.fabd.nxv4f32`, `llvm.aarch64.sve.add.nxv16i8`, `llvm.aarch64.sve.asrd.nxv2i64`, and `llvm.aarch64.sve.fcmla.nxv4f32`.
- Rust target-feature gating is central: all wrappers require `#[target_feature(enable = "sve")]`, and callers must uphold normal target-feature safety rules when invoking these APIs.
- Tests depend on `stdarch_test::assert_instr` under `#[cfg(test)]` to verify lowering against expected instruction mnemonics and immediate encodings.
- Arm ACLE documentation URLs in doc attributes define the intended public semantic contract for each intrinsic name.

## Risks And Invariants

- This file is generated and explicitly says not to modify it directly. Behavioral fixes should be made in `crates/stdarch-gen-arm/spec/` and regenerated, or manual changes may be overwritten.
- ABI fidelity is the main invariant. Each extern signature must match LLVM's exact scalable-vector type shape, predicate lane width, scalar immediate type, return type, and link name. A mismatch can miscompile or fail during LLVM lowering.
- Predicate conversion is easy to get wrong. Float32/int32 operations require `svbool4_t`, float64/int64 operations require `svbool2_t`, 16-bit operations require `svbool8_t`, and 8-bit operations often use the public 16-lane `svbool_t` directly.
- Unsigned operations often reinterpret through signed vector types to call LLVM. These conversions must remain bit-preserving; replacing them with numeric casts would change semantics.
- `_z`, `_m`, `_x`, and `_n` wrapper relationships encode Arm inactive-lane semantics. A seemingly simple delegation change can alter inactive lanes while preserving active-lane instruction names.
- Immediate wrappers rely on const assertions for valid encodings: `svasrd_n_s8/s16/s32/s64` require shifts in `1..=lane_bits`, `svcadd` allows rotations 90 or 270, `svcmla` allows 0/90/180/270, and `svcmla_lane_f32` also restricts lane index to `0..=1`.
- Some comparison aliases implement less-than/less-or-equal by swapping operands and using greater-than/greater-or-equal intrinsics. That is intentional but must preserve floating-point compare semantics, including NaN behavior as defined by the underlying SVE compare.
- Because all wrappers are unstable public APIs, generated names, signatures, docs, and feature attributes are part of the exposed `stdarch_aarch64_sve` surface even though the feature has not stabilized.

## Unresolved Cross-Chunk References

- The chunk ends in the middle of `svcmpgt_wide_u32`; its unsafe extern block, call, closing brace, scalar `_n` wrapper, and subsequent compare-less-than and later intrinsic families are in the next chunk.
- Helper definitions used heavily here, including `svdup_n_*`, `svsel_*`, conversion trait implementations, internal predicate type definitions, and const assertion macros, are outside this source slice or in `sve/mod.rs`.
- The generator specification under `crates/stdarch-gen-arm/spec/` is not visible here, so this report can describe emitted patterns but not the source data that produced them.
- Architecture-level safety requirements for calling `#[target_feature(enable = "sve")]` functions and any higher-level public re-export behavior are managed by surrounding `core_arch` modules outside this range.
- Later chunks may define additional overload families, tuple/lane forms, load/store intrinsics, and helper functions that complete the ACLE coverage and resolve forward references made by wrappers in this opening chunk.


### chunk_5392b772a940_0002 lines 5581-11248

# Chunk Research: chunk_5392b772a940_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 5581-11248

## Scope

This chunk is a generated section of Rust AArch64 SVE intrinsic wrappers in `core_arch`. It starts inside the already-declared `svcmpgt_wide_u32` body, contains the scalar wrapper `svcmpgt_wide_n_u32`, and then covers comparison, logical, count, tuple-construction, conversion, division, dot-product, duplication, XOR, reduction, exponent/extension, sign/zero-extension, and tuple-get wrapper families. It ends at the documentation for `svget3_s64`, before that function body and the remaining `svget3` family continue in the next chunk.

Every visible public wrapper is annotated with `#[target_feature(enable = "sve")]`, `#[inline]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`; most hardware-backed functions also carry `#[cfg_attr(test, assert_instr(...))]` expectations. The APIs are thin, lane-width-specialized Rust front ends over SVE LLVM intrinsics and helper wrappers elsewhere in the same generated module.

## APIs

Visible API families:

- Comparison wrappers: tail of `svcmpgt_wide_u32`, `svcmpgt_wide_n_u32`; full `svcmple_*` and `svcmplt_*` sets for `f32`, `f64`, signed integer, unsigned integer, scalar `_n`, and wide signed/unsigned element-width forms; `svcmpne_*` for float, signed, unsigned, scalar `_n`, and visible signed wide forms; and `svcmpuo_*` unordered float comparisons.
- Boolean/logical and bit-count wrappers: `svcnot_{s,u}{8,16,32,64}_{m,x,z}` and `svcnt_{f,s,u}{8/16/32/64}_{m,x,z}` plus `svcntb`, `svcnth`, `svcntw`, `svcntd`, pattern forms, and `svcntp_b{8,16,32,64}`.
- Vector packing and tuple creation: `svcompact_{f32,f64,s32,s64,u32,u64}` and `svcreate{2,3,4}_{f,s,u}*` for scalable tuple values.
- Numeric conversion: `svcvt_*_{m,x,z}` between `f32`/`f64`, signed 32/64-bit integers, and unsigned 32/64-bit integers.
- Arithmetic division: `svdiv_*` and `svdivr_*` for `f32`, `f64`, signed 32/64-bit integers, and unsigned 32/64-bit integers, including predicated `_m`, `_x`, `_z`, and scalar `_n` wrappers.
- Dot products: `svdot_lane_{s,u}{32,64}` with const lane index bounds, `svdot_{s,u}{32,64}`, and scalar `_n` variants.
- Duplication/broadcast: `svdup_lane_*`, `svdup_n_*` for predicates and scalar vector types, predicated `svdup_n_*_{m,x,z}`, `svdupq_lane_*`, and `svdupq_n_*` quadword constructors for bool, float, signed, and unsigned element types.
- XOR and XOR reduction: `sveor_b_z`, `sveor_{s,u}{8,16,32,64}_{m,x,z}`, scalar `_n` variants, and `sveorv_{s,u}{8,16,32,64}` reductions to scalar integers.
- Extension/extract operations: `svexpa_{f32,f64}`, `svext_{f,s,u}*<IMM3>`, signed `svextb`/`svexth`/`svextw` widening-within-lane wrappers, unsigned zero-extension equivalents, and the beginning of `svget2_*`/`svget3_*` tuple extraction via const `IMM_INDEX`.

The signatures consistently expose SVE newtypes such as `svbool_t`, `svfloat32_t`, `svint32_t`, `svuint32_t`, and tuple types like `svfloat32x2_t`. Unsigned APIs often call signed LLVM intrinsics or signed wrappers after converting with `.as_signed()` and convert results back with `.as_unsigned()`.

## Control Flow

The control flow is intentionally shallow and generated:

- Base `_m` or direct forms declare an `unsafe extern "unadjusted"` LLVM intrinsic with a `link_name`, convert predicate and unsigned argument representations as needed, call it inside `unsafe`, and return the converted result.
- Scalar `_n` forms usually duplicate a scalar with `svdup_n_*` and tail-call the vector form.
- `_x` forms usually call the `_m` form with the original active input or equivalent passthrough semantics.
- `_z` forms usually synthesize zeroing semantics by selecting zero into inactive lanes with `svsel_*` or by passing a zero vector as the inactive operand.
- Less-than and less-or-equal comparisons mostly reuse greater-than/greater-or-equal wrappers with operands swapped.
- Tuple constructors use `crate::intrinsics::simd::scalable::sve_tuple_create`; tuple getters use `sve_tuple_get` after `static_assert_range!` index validation.
- Const-immediate APIs such as `svdot_lane_*`, `svext_*`, and `svget*_*` enforce visible compile-time ranges with `static_assert_range!` before passing the const to LLVM or scalable tuple helpers.

There is no stored control state, looping, or branching beyond these wrapper delegations and compile-time range assertions.

## State And Data Model

This chunk owns no mutable global state. State is represented entirely by SVE vectors, predicates, tuple wrappers, and scalar immediate arguments passed through public functions.

Important data-model details:

- Predicate widths are normalized through `.sve_into()` to concrete forms such as `svbool2_t`, `svbool4_t`, `svbool8_t`, or full `svbool_t`, depending on element width.
- Predicated `_m`, `_x`, and `_z` wrappers encode inactive-lane policy in arguments rather than maintaining state.
- Unsigned operations are frequently ABI-compatible with signed scalable vector types and rely on representation-preserving conversions.
- `svdupq_n_*` uses fixed-size NEON-like vector aliases, `crate::mem::transmute`, `svundef_*`, `llvm.vector.insert.*`, and `svdupq_lane_*` to build repeated quadword patterns across the scalable vector.
- Boolean `svdupq_n_b*` constructs integer quadword vectors and compares them against zero under `svptrue_b*` predicates to produce `svbool_t`.

## Dependencies

This chunk depends heavily on earlier and later definitions in the same module:

- SVE type aliases/newtypes and conversion traits/methods: `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, vector tuple types, `.sve_into()`, `.as_signed()`, and `.as_unsigned()`.
- Helper wrappers outside this exact range, including many compare helpers (`svcmpge_*`, `svcmpgt_wide_u32`, signed wide compare helpers), selection helpers (`svsel_*`), predicate helpers (`svptrue_b*`), undefined-vector helpers (`svundef_*`), and table lookup helpers (`svtbl_*`).
- Scalar duplication functions in this same chunk are dependencies for many `_n` wrappers, while earlier lines in the file may call them too.
- Macros and intrinsics infrastructure: `static_assert_range!`, `crate::intrinsics::simd::scalable::{sve_tuple_create,sve_tuple_get}`, `crate::mem::transmute`, and `unsafe extern "unadjusted"` LLVM link names.
- LLVM AArch64 SVE intrinsics such as `llvm.aarch64.sve.cmple.wide.*`, `cmpne`, `fcmpuo`, `cnt`, `compact`, `fcvt/scvtf/ucvtf/fcvtzs/fcvtzu`, `fdiv/sdiv/udiv`, `sdot/udot`, `dup`, `eor`, `eorv`, `ext`, `sxt*`, and `uxt*`.

## Risks

- The chunk boundaries split real functions: line 5581 is inside `svcmpgt_wide_u32`, and line 11248 is only the doc for `svget3_s64`. Any merged report must reconcile these with adjacent chunks to avoid misattributing API ownership.
- Many wrappers are unsafe at the implementation boundary even though most public functions are safe. Correctness depends on exact LLVM `link_name`, ABI signature, predicate width, and signed/unsigned representation conversions.
- Generated repetition makes copy/generator mistakes hard to spot. A wrong intrinsic suffix such as `nxv4i32` versus `nxv2i64`, wrong predicate width, or wrong assert instruction would silently affect only one specialization.
- `_z` wrappers for division and XOR use helper selection/zeroing before calling `_m`; any mismatch with Arm ACLE inactive-lane semantics would be systematic across element widths.
- Const-index APIs depend on `static_assert_range!`; if const validation or LLVM immediate lowering changes, out-of-range lane/extract indexes could become compile errors or backend errors in different ways.
- `svdupq_n_*` relies on `transmute` from Rust arrays into fixed SIMD vector aliases plus insertion into scalable vectors. Layout assumptions are local compiler/target contracts rather than ordinary Rust data-layout guarantees.
- Some visible link names are unusual enough to merit adjacent verification during merge, notably `llvm.aarch64.sve.eor.z.nvx16i1` and the `fexpa` link names with trailing spaces in their string literals.

## Unresolved Cross-Chunk References

- The full declaration and doc block for `svcmpgt_wide_u32` begin before line 5581; only its final extern block close, call, and closing brace are in this chunk.
- `svcmple_*` and `svcmplt_*` call comparison helpers such as `svcmpge_*` and `svcmpgt_*` that are defined in earlier chunks.
- Many `_z`, duplication, and boolean construction wrappers call helpers outside this chunk, including `svsel_*`, `svptrue_b*`, `svundef_*`, and `svtbl_*`.
- The `svget3` family continues after line 11248. The body of `svget3_s64` and unsigned `svget3` variants are outside this chunk.
- This generated file's imports, type definitions, test macros, feature gates, and surrounding module context are outside the line range and must be consulted for a complete per-file report.


### chunk_2cde51c97ce1_0003 lines 11249-16146

# Chunk Research: chunk_2cde51c97ce1_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 11249-16146

## Scope And Role

This chunk is a generated Rust `core_arch` SVE intrinsic slice. It starts in the middle of the tuple-extraction family, at `svget3_s64`, continues through tuple extraction, vector index construction, scalar insertion, last-active-lane extraction, and then covers a large block of unsafe SVE load wrappers. The range ends at the start of the two-vector tuple load family, after the body of `svld2_s8` and immediately before the documentation for `svld2_s16`.

Every public item is gated with `#[target_feature(enable = "sve")]` and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most wrappers are also `#[inline]`; instruction-test mappings use `#[cfg_attr(test, assert_instr(...))]`.

## APIs Covered

Non-memory APIs:

- `svget3_*` and `svget4_*` extract one vector from 3-vector or 4-vector tuple types using a const `IMM_INDEX` and `crate::intrinsics::simd::scalable::sve_tuple_get`. `static_assert_range!` constrains indexes to `0..=2` for `svget3_*` and `0..=3` for `svget4_*`.
- `svindex_s{8,16,32,64}` create linear series via LLVM SVE `index` intrinsics. The unsigned `svindex_u*` wrappers forward through the signed form and reinterpret with `.as_unsigned()`.
- `svinsr_n_{f32,f64,s8,s16,s32,s64}` insert a scalar into a shifted vector via LLVM SVE `insr` intrinsics. Unsigned `svinsr_n_u*` wrappers reinterpret operands through signed wrappers.
- `svlasta_*` and `svlastb_*` extract active-lane scalar values under a predicate. Floating and integer signed forms bind to LLVM `lasta`/`lastb`; unsigned forms reuse signed wrappers and reinterpret the scalar result with `.as_unsigned()`.

Memory-load APIs:

- `svld1_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` are basic predicated loads. Unsigned integer loads forward through signed integer loads.
- `svld1_gather_*` unextended gather loads cover signed/unsigned 32-bit and 64-bit vector indices, byte offsets, vector-of-address bases (`u32base`, `u64base`), scalar offsets, and scalar indexes. Floating and signed integer variants call LLVM directly where needed; unsigned variants generally reuse signed forms.
- `svld1_vnum_*` loads from `base.offset(svcnt*() * vnum)` for one vector-length-scaled block past `base`.
- `svld1ro_*` and `svld1rq_*` load and replicate a 1-element or quadword pattern across the scalable vector. Unsigned integer variants again forward through signed loads.
- Sign-extending loads use `svld1sb_*`, `svld1sh_*`, and `svld1sw_*` families for normal, `vnum`, gather offset/index, and vector-base gather forms. They return wider signed or unsigned SVE vectors after sign extension.
- Zero-extending loads use `svld1ub_*`, `svld1uh_*`, and `svld1uw_*` families for normal, `vnum`, gather offset/index, and vector-base gather forms. They return wider signed or unsigned SVE vectors after zero extension.
- `svld2_f32`, `svld2_f64`, and `svld2_s8` begin the two-vector tuple load family using LLVM `ld2.sret` intrinsics. The rest of `svld2_*` is outside this chunk.

## Control Flow

The control flow is intentionally shallow and wrapper-like:

1. Public functions normalize Rust-facing types into the type expected by LLVM intrinsics.
2. Direct wrappers declare a local `unsafe extern "unadjusted"` intrinsic with an `aarch64` `link_name`.
3. Predicates are converted from public `svbool_t` to lane-width predicates such as `svbool2_t`, `svbool4_t`, or `svbool8_t` by `pg.sve_into()` where the LLVM intrinsic requires element-width-specific predicates.
4. Signed/unsigned aliases forward to a canonical implementation and reinterpret with `.as_signed()` / `.as_unsigned()`.
5. Widening loads often receive a narrow LLVM vector such as `nxv4i8`, `nxv4i16`, `nxv2i8`, or `nxv2i32`, then widen through `crate::intrinsics::simd::simd_cast`.
6. Index-form vector-base gathers convert element indexes to byte offsets with `index.unchecked_shl(0|1|2|3)` depending on element width.
7. `vnum` wrappers compute an adjusted pointer with `base.offset(svcntb/svcnth/svcntw/svcntd() as isize * vnum as isize)` and delegate to the corresponding non-`vnum` load.

There are no loops, branches, allocation paths, or persistent state machines in this chunk.

## State And Data Effects

Most non-load wrappers are pure value transformations over SVE registers and predicates, but they may lower to target-specific CPU instructions. The load functions are `unsafe` because they dereference memory for each active predicate lane.

For pointer-based loads, caller-visible state effects are memory reads from the calculated active-lane addresses. Inactive predicate lanes are governed by the hardware intrinsic semantics rather than explicit Rust branching. Gather APIs multiply risk because each lane can address different memory.

Vector-base gather APIs take address bits in `svuint32_t` or `svuint64_t` lanes. Their documentation notes that these addresses lack Rust pointer provenance and are similar to recreating pointers from exposed integer addresses. This is a stronger aliasing/provenance caveat than ordinary `*const T` base plus offset APIs.

The `vnum` families depend on the current SVE vector length, which is not compile-time fixed. Address displacement therefore varies with runtime vector length and the element count function used by each wrapper.

## Dependencies

- Public SVE vector, predicate, and tuple types such as `svint32_t`, `svuint64_t`, `svfloat32_t`, `svbool_t`, `svfloat32x2_t`, `svint64x4_t`, and internal `nxv*i*` vector types are defined elsewhere in the same AArch64 SVE module.
- `crate::intrinsics::simd::scalable::sve_tuple_get` implements tuple lane extraction for `svget3_*` and `svget4_*`.
- `crate::intrinsics::simd::simd_cast` performs vector widening and reinterpretation for sign- and zero-extending loads.
- Conversion helpers `.as_signed()`, `.as_unsigned()`, and `.sve_into()` are required throughout this chunk.
- `static_assert_range!` enforces const immediate ranges for tuple extraction.
- `svcntb`, `svcnth`, `svcntw`, and `svcntd` are external SVE count helpers used by `vnum` pointer arithmetic.
- The backend contract depends on LLVM AArch64 SVE intrinsic names including `llvm.aarch64.sve.index.*`, `insr.*`, `lasta.*`, `lastb.*`, `ld1.*`, `ld1ro.*`, `ld1rq.*`, gather variants, scalar-offset gather variants, and `ld2.sret.*`.
- Test-only `assert_instr` names encode expected instruction mnemonics such as `index`, `insr`, `lasta`, `lastb`, `ld1b`, `ld1h`, `ld1w`, `ld1d`, `ld1sb`, `ld1sh`, `ld1sw`, `ld1rob`, `ld1roh`, `ld1row`, `ld1rod`, `ld1rqb`, `ld1rqh`, `ld1rqw`, `ld1rqd`, `ld2w`, `ld2d`, and `ld2b`.

## Risks And Invariants

- The function-to-LLVM-name mapping is the critical invariant. A wrong `nxv` suffix, predicate width, signed/unsigned extension mode, or gather addressing mode would compile but lower to the wrong instruction semantics.
- `svget3_*` and `svget4_*` rely on compile-time range checks. Removing or weakening `static_assert_range!` would allow invalid tuple extraction immediates.
- Unsigned wrappers often call signed wrappers and reinterpret bits. This is correct for many SVE integer operations but makes type-conversion correctness dependent on the canonical signed implementation.
- Zero-extending loads use a two-step pattern: call an intrinsic returning a signed narrow vector, reinterpret the narrow result as unsigned, then `simd_cast` to the wider unsigned vector. Sign-extending loads instead cast from the signed narrow vector. Reversing this order would change extension semantics.
- `index.unchecked_shl(...)` assumes fixed, small shifts derived from element size. It still pushes overflow and invalid-shift reasoning into generated-code invariants, especially for large signed `index` values.
- `base.offset(...)` in `vnum` wrappers inherits Rust pointer-offset requirements and additionally multiplies `vnum` by a runtime SVE vector element count. Overflows in the `isize` multiplication or out-of-object offsets are caller safety obligations.
- Gather load docs state `pointer::offset` constraints per active lane; users must supply valid addresses for every active predicate bit, not merely for the first lane.
- Vector-base gather APIs expose a provenance risk: lane address integers are not ordinary Rust pointers, so validity and aliasing guarantees cannot be checked by the type system.
- The chunk is generated and highly repetitive. Mechanical consistency is more important than local refactoring; hand edits could easily break only one type-width specialization.

## Unresolved Cross-Chunk References

- Lines before 11249 contain the start of `svget3_*`, including the `f32`, `f64`, `s8`, `s16`, and `s32` variants. This chunk begins mid-family at `svget3_s64`.
- The definitions of SVE public types, internal `nxv*` types, conversion traits, `static_assert_range!`, and count helpers are outside this range.
- The `svld2_*` family continues after line 16146 with at least `svld2_s16`, `svld2_s32`, `svld2_s64`, unsigned variants, and likely `vnum` tuple-load variants.
- Store, arithmetic, predicate-construction, and additional tuple APIs using the same generated conventions appear in other chunks of `generated.rs`.
- Safety documentation refers to `pointer::offset` and `core::ptr::with_exposed_provenance`; the deeper Rust memory-model contract is outside this generated wrapper chunk.


### chunk_61420b4026dc_0004 lines 16147-20009

# Chunk Research: chunk_61420b4026dc_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 16147-20009

## Scope

This chunk is a generated AArch64 SVE intrinsic slice. It contains 217 complete public unsafe wrappers plus the start of one trailing documentation block whose function body is after the requested range. The visible APIs cover tuple loads (`svld2`, `svld3`, `svld4`), unextended first-faulting loads (`svldff1`), first-faulting gathers, vector-numbered first-faulting loads, and sign/zero-extending first-faulting gather/load variants.

Every complete function is marked `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most also carry `#[cfg_attr(test, assert_instr(...))]` to bind tests to the expected SVE instruction mnemonic such as `ld2h`, `ld3w`, `ld4d`, `ldff1b`, `ldff1h`, `ldff1w`, or `ldff1d`.

## APIs

Tuple-load wrappers in this range:

- `svld2_s16`, `svld2_s32`, `svld2_s64`, `svld2_u8`, `svld2_u16`, `svld2_u32`, `svld2_u64`.
- `svld2_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.
- `svld3_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` and `svld3_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.
- `svld4_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` and `svld4_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.

Unextended first-faulting load wrappers:

- Contiguous loads `svldff1_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.
- Gather-by-vector-index and gather-by-vector-offset forms for signed and unsigned 32-bit and 64-bit index/offset vectors, returning matching `f32`, `f64`, `s32`, `s64`, `u32`, or `u64` vectors.
- Gather-by-base-vector forms `svldff1_gather_u32base_*` and `svldff1_gather_u64base_*`, plus scalar `index` and scalar byte `offset` variants.
- Vector-numbered contiguous forms `svldff1_vnum_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}`.

Extending first-faulting wrappers:

- Sign-extending contiguous loads `svldff1sb_*`, `svldff1sh_*`, and `svldff1sw_*`, including `vnum` variants.
- Sign-extending gather forms over signed/unsigned 32-bit and 64-bit offset/index vectors and u32/u64 base-vector forms.
- Zero-extending gather forms visible from `svldff1ub_gather_*`, `svldff1uh_gather_*`, and `svldff1uw_gather_*`; this chunk ends before the zero-extend gather family is complete.

Wrappers that directly lower to LLVM declare a local `unsafe extern "unadjusted"` intrinsic with a `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`. Examples include `llvm.aarch64.sve.ld2.sret.*`, `llvm.aarch64.sve.ld3.sret.*`, `llvm.aarch64.sve.ld4.sret.*`, `llvm.aarch64.sve.ldff1.*`, and `llvm.aarch64.sve.ldff1.gather.*`. Other wrappers are typed aliases implemented by casting pointers or vector values and delegating to a signed canonical wrapper.

## Control Flow

The control flow is intentionally shallow and generated:

1. Public wrapper receives a predicate `pg`, pointer/base/offset/index operands, and sometimes `vnum`.
2. For direct LLVM-backed wrappers, the function declares a local extern intrinsic and immediately calls it.
3. Predicate width is adapted with `pg.sve_into()` when the LLVM intrinsic requires `svbool2_t`, `svbool4_t`, or `svbool8_t`; byte-lane forms often pass `svbool_t` directly.
4. Unsigned wrappers commonly call the signed equivalent through `base.as_signed()`, `indices.as_signed()`, `offsets.as_signed()`, or `bases.as_signed()`, then return `.as_unsigned()` or `.as_signed()` as needed.
5. `*_vnum_*` wrappers compute `base.offset(svcntb|svcnth|svcntw|svcntd() as isize * vnum as isize)` and then call the non-`vnum` load.
6. Scalar `index` wrappers for base-vector gathers scale element indexes with `index.unchecked_shl(2)` for 32-bit elements and `index.unchecked_shl(3)` for 64-bit elements, then delegate to byte-offset variants.

There are no loops, branches, allocation paths, locks, or persistent local state in this chunk. Architectural first-fault behavior, active-lane selection, FFR updates, and constrained-unpredictable inactive-lane values are delegated to the SVE instruction selected by LLVM.

## State And Side Effects

All complete APIs are `unsafe` memory-access intrinsics. Their side effects are data loads from addresses selected by `pg`, the base pointer or base-vector operand, and any lane-specific index/offset operands.

First-faulting APIs additionally depend on and update architectural first-fault state. The docs repeatedly state that active lanes are governed by `pg`, the first-fault register (`FFR`), and first-faulting behavior; result lanes corresponding to inactive FFR lanes may have constrained-unpredictable values. This makes these wrappers stateful with respect to SVE FFR even though the Rust function bodies contain no explicit state variables.

Tuple-load APIs return tuple vector types such as `svint16x2_t`, `svfloat32x3_t`, or `svuint64x4_t`. They load interleaved multi-vector data and rely on the caller to provide valid memory for every active element of every tuple component.

Gather-by-base-vector forms accept integer vectors of addresses (`svuint32_t` or `svuint64_t`). Their docs warn that these lane addresses lack Rust pointer provenance and behave similarly to exposed-provenance pointer construction before dereference.

## Dependencies

This chunk depends on the surrounding `core_arch::aarch64::sve` generated type and helper surface:

- SVE vector and predicate types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint32_t`, `svuint64_t`, and tuple types like `svint16x2_t`.
- Conversion helpers such as `sve_into()`, `as_signed()`, and `as_unsigned()`.
- SVE vector-length helpers `svcntb`, `svcnth`, `svcntw`, and `svcntd`.
- Rust pointer APIs `offset` and pointer signedness conversion methods.
- LLVM AArch64 SVE intrinsic symbols named by `link_name`.
- The unstable `stdarch_aarch64_sve` feature gate and test-only `assert_instr` machinery.
- Arm intrinsic naming and instruction semantics referenced by the generated rustdoc links.

## Risks And Invariants

- Memory safety is entirely caller-controlled. Pointer `offset` safety, dereference validity, alignment expectations, and per-active-lane address validity must hold for every active lane.
- `vnum` arithmetic scales by runtime vector length. Large positive or negative `vnum` values can make `base.offset(...)` invalid, and the vector length is not known at compile time.
- `index.unchecked_shl(2)` and `index.unchecked_shl(3)` are unchecked scalar shifts used to scale base-vector gather indexes to byte offsets. Callers and generators must preserve the intended element-size relationship.
- First-faulting loads expose FFR-dependent semantics. Consumers must not assume inactive or post-fault lanes are zeroed or preserved unless the architecture guarantees it for a specific operation.
- Address-vector gather APIs are provenance-sensitive. Integer lane addresses can be invalid or non-provenanced even if the numeric value appears plausible.
- Many unsigned wrappers are thin signed-wrapper aliases. A wrong `.as_signed()` or `.as_unsigned()` delegation would compile but could select the wrong intrinsic shape, return type, or lane interpretation.
- Predicate-width conversion is an important invariant. Element widths must use the matching `svbool2_t`, `svbool4_t`, `svbool8_t`, or full `svbool_t` LLVM signature.
- `link_name` strings are ABI-critical. The Rust signatures, return tuple types, and LLVM scalable-vector suffixes such as `nxv16i8`, `nxv8i16`, `nxv4i32`, and `nxv2i64` must remain synchronized.
- `assert_instr` names must match the lowering instruction width. Since this file is generated and highly repetitive, mechanical edits can silently introduce wrong instruction assertions or wrong wrapper delegation.

## Unresolved Cross-Chunk References

- The `svld2` family starts before this chunk with `svld2_s8`; line 16147 begins at the documentation for `svld2_s16`, so complete tuple-load family coverage requires the previous chunk.
- The file-level imports, type aliases, helper traits/methods, feature gates, generation context, and earlier SVE intrinsic families are outside this range.
- The zero-extending first-faulting gather family continues after this chunk. Lines 20004-20009 only show the start of the rustdoc block for `svldff1uw_gather_u64offset_s64`; the attributes, signature, and implementation are in the next chunk.
- Some functions in this chunk delegate to canonical wrappers in earlier or later code. Examples include unsigned tuple loads delegating to signed tuple loads, unsigned first-fault gathers delegating to signed variants, and base/index convenience wrappers delegating to base/offset variants.
- The exact semantics of FFR updates, fault suppression, constrained-unpredictable lanes, and gather addressing require Arm architectural documentation and the LLVM lowering contract, not just this generated Rust wrapper slice.


### chunk_a7b3598d1453_0005 lines 20010-23921

# Chunk Research: chunk_a7b3598d1453_0005

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 20010-23921

## Scope

This chunk is a generated Rust `core_arch` SVE intrinsic wrapper slice. It begins in the middle of the first-faulting load family and ends just after the `_x` scalar-immediate signed 8-bit multiply-add wrapper, with the next `svmad_s8_z` documentation starting at the boundary.

The visible APIs cover:

- first-faulting SVE loads and gathers (`svldff1*`),
- non-faulting loads (`svldnf1*`),
- non-temporal loads (`svldnt1*`),
- vector length queries (`svlen_*`),
- logical shift left wrappers (`svlsl*`),
- logical shift right wrappers (`svlsr*`),
- the start of multiply-add wrappers (`svmad_f32*`, `svmad_f64*`, `svmad_s8_m`, `svmad_n_s8_m`, `svmad_s8_x`, `svmad_n_s8_x`).

Every visible function is marked `#[target_feature(enable = "sve")]` and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Many direct wrappers also have `#[cfg_attr(test, assert_instr(...))]` to check the expected AArch64 instruction mnemonic.

## APIs And Behavior

- `svldff1*_gather_*` wrappers expose first-faulting gathers using vector offsets, vector bases, scalar offsets, or scalar indices. The signed-return variants generally delegate to unsigned-return variants and call `.as_signed()`. Unsigned-offset variants often delegate to signed-offset implementations with `offsets.as_signed()` or `indices.as_signed()`.
- Direct first-faulting zero-extending loads include `svldff1ub_s16`, `svldff1ub_s32`, `svldff1uh_s32`, `svldff1ub_s64`, `svldff1uh_s64`, and `svldff1uw_s64`, with unsigned aliases `svldff1ub_u16`, `svldff1ub_u32`, `svldff1uh_u32`, `svldff1ub_u64`, `svldff1uh_u64`, and `svldff1uw_u64`.
- `svldff1*_vnum_*` wrappers implement vector-numbered first-faulting loads by computing `base.offset(svcnth()/svcntw()/svcntd() * vnum)` and then calling the corresponding base load.
- Gather index wrappers convert index scaling into byte offsets where needed. For example, `svldff1uh_gather_*base_index_*` uses `index.unchecked_shl(1)` and `svldff1uw_gather_*base_index_*` uses `index.unchecked_shl(2)`.
- `svldnf1_*`, `svldnf1sb/sh/sw_*`, and `svldnf1ub/uh/uw_*` expose non-faulting loads for native-width and sign/zero-extending forms. Unsigned forms are thin signed-form aliases plus `.as_unsigned()`.
- `svldnf1*_vnum_*` uses the same `base.offset(svcnt*() * vnum)` pattern as first-faulting loads, but delegates to non-faulting base loads.
- `svldnt1_*` exposes non-temporal loads for float, signed integer, and unsigned integer vector types. Unsigned forms delegate to signed forms via pointer/type reinterpretation and `.as_unsigned()`.
- `svldnt1_vnum_*` again performs vector-numbered address calculation before calling the base non-temporal load.
- `svlen_f32`, `svlen_f64`, `svlen_s8`, `svlen_s16`, `svlen_s32`, `svlen_s64`, `svlen_u8`, `svlen_u16`, `svlen_u32`, and `svlen_u64` ignore their vector operand and return the active vector length by calling `svcntw`, `svcntd`, `svcntb`, or `svcnth`.
- `svlsl_*` and `svlsr_*` implement logical shifts for 8/16/32/64-bit lanes. The `_m` forms call LLVM SVE shift intrinsics or signed equivalents; `_n_*` forms duplicate a scalar shift count with `svdup_n_*`; `_x` forms delegate to `_m`; `_z` forms zero inactive lanes using `svsel_*` and `svdup_n_*(0)` before calling `_m`.
- `svlsl_wide_*` and `svlsr_wide_*` use a 64-bit vector shift operand (`svuint64_t`) across narrower lane types. Signed narrow-width `_m` forms call `llvm.aarch64.sve.lsl.wide.*` or `llvm.aarch64.sve.lsr.wide.*`; unsigned forms delegate through `.as_signed()` / `.as_unsigned()`.
- `svmad_f32_*` and `svmad_f64_*` expose floating multiply-add. `_m` calls `llvm.aarch64.sve.fmad.*`; `_n` duplicates the scalar third operand; `_x` delegates to `_m`; `_z` zeroes inactive `op1` lanes before calling `_m`.
- `svmad_s8_m`, `svmad_n_s8_m`, `svmad_s8_x`, and `svmad_n_s8_x` expose the first signed integer multiply-add wrappers in this chunk. The visible signed 8-bit `_z` documentation begins at line 23921 but the function body is outside the requested range.

## Control Flow

The chunk has no loops, branches, or complex runtime control flow. It is generated as a chain of small wrappers with three common patterns:

1. Direct intrinsic bridge: declare an `unsafe extern "unadjusted"` function with an AArch64 LLVM intrinsic `link_name`, convert predicate/vector operands into the expected ABI type, call the intrinsic, and convert the result back to the public SVE vector type.
2. Alias wrapper: call a canonical signed, unsigned, `_m`, or offset form, then reinterpret the result using `.as_signed()` or `.as_unsigned()`.
3. Convenience wrapper: synthesize operands before delegating, such as duplicating scalar immediates with `svdup_n_*`, zeroing inactive lanes with `svsel_*`, or computing vector-numbered addresses with `base.offset(...)`.

Unsafe load wrappers rely on caller-side memory validity and SVE first-fault/non-faulting semantics. Safe arithmetic wrappers still contain small internal unsafe calls to LLVM intrinsics where required.

## State And Data Effects

- The wrappers do not allocate storage, mutate Rust-visible global state, or maintain local persistent state.
- First-faulting load APIs interact with architectural first-fault behavior and the first-fault register (`FFR`). The documentation warns that inactive FFR lanes can produce constrained-unpredictable result values.
- Load functions dereference calculated memory addresses for active lanes. Gather vector-base forms explicitly document that integer base lanes lack Rust pointer provenance and are similar to exposed-provenance pointer construction.
- Non-faulting loads and non-temporal loads affect memory-access behavior at the hardware level but do not mutate Rust state directly.
- Arithmetic wrappers produce vector values only. Predicated `_z` forms synthesize zeroed inactive `op1` lanes before delegating; `_m` and `_x` behavior is delegated to the underlying SVE intrinsic convention.

## Dependencies

- Public SVE vector and predicate types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint*_t`, `svuint*_t`, `svfloat*_t`, and raw scalable vector aliases such as `nxv2i8`, `nxv4u16`, and `nxv16i8` are defined outside this chunk.
- Conversion helpers `.sve_into()`, `.as_signed()`, `.as_unsigned()`, pointer `.as_signed()`, and `crate::intrinsics::simd::simd_cast` are required for ABI and public-type normalization.
- Address-length helpers `svcntb`, `svcnth`, `svcntw`, and `svcntd` are used by `vnum` and `svlen_*` wrappers and are defined elsewhere in the same module/file.
- Scalar duplication and selection helpers `svdup_n_*` and `svsel_*` are used by `_n` and `_z` variants and are outside this line range.
- LLVM AArch64 SVE intrinsic names are hard-coded through `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, including `llvm.aarch64.sve.ldff1.*`, `ldnf1.*`, `ldnt1.*`, `lsl.*`, `lsl.wide.*`, `lsr.*`, `lsr.wide.*`, `fmad.*`, and `mad.*`.
- Rust attributes `#[target_feature]`, `#[unstable]`, and `#[cfg_attr(test, assert_instr(...))]` tie this generated API to nightly stdarch feature gating and instruction-level tests.

## Risks And Invariants

- The wrapper matrix is highly regular; small signature or conversion mistakes can silently bind the wrong lane width, signedness, predicate width, or LLVM intrinsic.
- The `unsafe extern "unadjusted"` declarations must exactly match LLVM intrinsic ABI expectations. Predicate widths such as `svbool2_t`, `svbool4_t`, and `svbool8_t` must align with result lane widths.
- Safety docs are part of the public contract for unsafe loads. First-faulting load wrappers must preserve the FFR and constrained-unpredictable lane caveats; gather-base wrappers must preserve the provenance warning.
- `vnum` wrappers use `pointer::offset`, so the computed offset must satisfy Rust pointer offset rules despite being derived from SVE vector lengths and an `i64` `vnum`.
- Gather index wrappers use `unchecked_shl` to scale element indices. This assumes fixed scale values matching element size and relies on the intrinsic contract rather than checked Rust overflow behavior.
- `_z` arithmetic forms rely on `svsel_*` plus zero duplication to emulate zeroing inactive lanes before calling `_m`. Changing that delegation would alter inactive-lane semantics.
- Unsigned integer shift wrappers delegate through signed implementations. This is valid only as a bit reinterpretation around logical shift intrinsics; replacing it with arithmetic signed behavior would be incorrect.
- The generated docs and `assert_instr` attributes should remain synchronized with the called intrinsic family (`ldff1b/h/w`, `ldnf1`, `ldnt1`, `lsl`, `lsr`, `fmad`, `mad`).

## Unresolved Cross-Chunk References

- The chunk starts after the documentation and likely earlier sibling wrappers for `svldff1uw_gather_u64offset_s64`; the source context before line 20010 is needed to see the complete first API item.
- Several canonical first-faulting gather targets called at the start of this chunk are defined earlier, including `svldff1ub_gather_s64offset_u64`, `svldff1uh_gather_s64offset_u64`, and `svldff1uw_gather_s64offset_u64`.
- Helper APIs used throughout this range, including `svcnt*`, `svdup_n_*`, `svsel_*`, conversion traits/methods, scalable vector aliases, and predicate conversion types, are defined outside this chunk.
- The line range ends at the documentation for `svmad_s8_z`; the signed 8-bit `_z` implementation and subsequent signed/unsigned multiply-add matrix continue in the next chunk.
- The file-level module imports, generated-file provenance, feature gates, and any enclosing cfg/module structure are outside the requested range.


### chunk_e4d5232b04f7_0006 lines 23922-29514

# Chunk Research: chunk_e4d5232b04f7_0006

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 23922-29514

## Scope

This chunk is a generated Rust `core_arch` AArch64 SVE intrinsic segment. It exports 550 `pub fn` wrappers for arithmetic, reduction, predicate, and matrix multiply intrinsics. The range starts in the middle of the `svmad_s8` group at `svmad_s8_z` and ends in the middle of the `svnmad_f64` group after `svnmad_n_f64_x`; the remaining `svnmad_f64_z` wrapper begins at the boundary but is outside this chunk.

Every visible public function is annotated with `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most functions also carry Arm documentation links and `#[cfg_attr(test, assert_instr(...))]` expectations tying Rust wrappers to expected SVE instructions.

## APIs

The exported API families visible in this range are:

- `svmad_*`: multiply-add, multiplicand-first variants for signed and unsigned integer vectors. The chunk contains `svmad_s8_z` and `svmad_n_s8_z` only for 8-bit signed because `_m`/`_x` are in the previous chunk, then complete signed 16/32/64 and unsigned 8/16/32/64 `_m`, `_x`, `_z`, and `_n_*` forms.
- `svmax_*`, `svmaxnm_*`, `svmaxv_*`, and `svmaxnmv_*`: vector maximum, floating maximum-number, and scalar reductions over `f32`, `f64`, signed integers, and unsigned integers.
- `svmin_*`, `svminnm_*`, `svminv_*`, and `svminnmv_*`: vector minimum, floating minimum-number, and scalar reductions over the same type set.
- `svmla_*` and `svmls_*`: multiply-add and multiply-subtract families. These include floating and integer vector/scalar immediate forms, unsigned wrappers via signed reinterpretation, and `svmla_lane_f32/f64` plus `svmls_lane_f32/f64` const-immediate lane forms.
- `svmmla_f32`, `svmmla_f64`, `svmmla_s32`, and `svmmla_u32`: matrix multiply-accumulate wrappers mapping directly to SVE MMLA LLVM intrinsics.
- `svmov_b_z`: predicate move under a predicate, implemented through `svsel_b`.
- `svmsb_*`: multiply-subtract, multiplicand-first wrappers for floating, signed integer, and unsigned integer vectors.
- `svmul_*`, `svmulh_*`, and `svmulx_*`: multiply, high-half multiply for signed/unsigned integers, and floating extended multiply.
- `svnand_b_z`: predicate bitwise NAND under zeroing predicate semantics.
- `svneg_*`: floating and signed integer negate wrappers with `_m`, `_x`, and `_z` inactive-lane variants.
- `svnmad_f32_*` and partial `svnmad_f64_*`: negated multiply-add, multiplicand-first floating wrappers. `svnmad_f64_z` and later forms are cross-chunk.

The wrappers use SVE vector types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svint*_t`, `svuint*_t`, and `svfloat*_t`, plus Rust scalar types for `_n_` forms. Public scalar reductions return plain Rust scalars like `i8`, `u64`, `f32`, or `f64`.

## Control Flow

There is no data-dependent runtime branching in this chunk. Control flow is a generated wrapper graph:

1. Base `_m` wrappers declare an `unsafe extern "unadjusted"` LLVM intrinsic symbol with a `#[cfg_attr(target_arch = "aarch64", link_name = "...")]` and call it in an `unsafe` block.
2. `_n_` wrappers duplicate scalar operands into SVE vectors with `svdup_n_*` and delegate to the vector form.
3. `_x` wrappers generally delegate to `_m` with the same operands. For inactive lanes, this exposes architectural don't-care/merge behavior through the underlying intrinsic or through the selected active operand.
4. `_z` wrappers zero inactive lanes by applying `svsel_*` to `op1` with an all-zero vector before delegating to `_m`.
5. Unsigned integer wrappers often reinterpret inputs with `.as_signed()`, call the corresponding signed intrinsic or signed LLVM vector operation, and convert back with `.as_unsigned()`.
6. Reduction wrappers call reduction LLVM intrinsics directly and return scalar values.
7. Lane wrappers use `static_assert_range!` on `IMM_INDEX`, then pass the const immediate to the LLVM lane intrinsic.

The predicate conversion pattern depends on element width. For 8-bit lane predicates the public `svbool_t` is often passed directly; for wider lanes the wrappers use `pg.sve_into()` to produce `svbool8_t`, `svbool4_t`, or `svbool2_t`.

## State

This chunk has no mutable local or global state. Its observable state is compile-time API surface and generated linkage metadata:

- Public Rust function names and signatures define the SVE intrinsic API exposed to users of unstable `stdarch_aarch64_sve`.
- `#[target_feature(enable = "sve")]` is part of the call contract: callers must satisfy SVE availability rules.
- LLVM `link_name` strings encode the true backend dependency, for example `llvm.aarch64.sve.mad.nxv8i16`, `llvm.aarch64.sve.fmax.nxv4f32`, `llvm.aarch64.sve.fmla.lane.nxv4f32`, high multiply families such as `llvm.aarch64.sve.umulh.nxv16i8`, and `llvm.aarch64.sve.fnmad.nxv2f64`.
- `assert_instr` attributes encode test expectations for instruction selection, including `mad`, `fmax`, `smax`, `umax`, `fmaxnm`, `fmaxv`, `smaxv`, `umaxv`, `fmin`, `smin`, `umin`, `fminnm`, `fminv`, `sminv`, `uminv`, `fmla`, `mla`, `fmls`, `mls`, `fmmla`, `smmla`, `ummla`, `mov`, `fmsb`, `msb`, `fmul`, `mul`, `smulh`, `umulh`, `fmulx`, `nand`, `fneg`, `neg`, and `fnmad`.

The generated code relies on SVE vector values being opaque architecture vector values; aside from signed/unsigned reinterpretation and scalar duplication, it does not store or inspect lanes.

## Dependencies

This chunk depends on surrounding definitions in the same module or generated file:

- Type aliases/newtypes for `svbool_t`, element-width predicate types, signed/unsigned integer vectors, and floating vectors.
- Helper methods and conversions such as `sve_into()`, `.as_signed()`, and `.as_unsigned()`.
- Existing intrinsic wrappers referenced but not defined in this chunk, especially previous-chunk `svmad_s8_m` and `svmad_s8_x`.
- Duplication and selection helpers such as `svdup_n_s8`, `svdup_n_u64`, `svdup_n_f32`, `svsel_s32`, `svsel_u16`, `svsel_f64`, and `svsel_b`.
- The `static_assert_range!` macro used by lane-immediate APIs.
- The Rust compiler backend's support for `extern "unadjusted"` and the named LLVM AArch64 SVE intrinsics.

The Arm documentation URLs embedded in `#[doc]` attributes are external documentation dependencies for API semantics, but they are not used at compile time.

## Risks And Edge Cases

- The chunk boundaries cut through API families. `svmad_s8_z` delegates to `svmad_s8_m`, which is not visible here; the end of the chunk exposes the docs and header for `svnmad_f64_z` but not the function body.
- Wrapper correctness is highly dependent on exact operand ordering. Families with similar names differ semantically: `svmad` is multiplicand-first, `svmla` is addend-first, `svmls` is minuend-first, `svmsb` is multiplicand-first subtract, and `svnmad` is negated multiply-add.
- `_z` forms zero inactive lanes by zeroing `op1` before the operation. This is correct for these generated forms but easy to misread as masking the final result after computation.
- Unsigned wrappers that route through signed vectors rely on bit-preserving reinterpretation and equivalent LLVM instruction behavior for the operation family. This is expected for many arithmetic and bit-pattern operations, but signed versus unsigned maximum/minimum and high multiply use separate LLVM intrinsics where required.
- Floating `max/min` and `maxnm/minnm` differ in NaN handling. The wrapper names and LLVM intrinsic names must remain aligned, or behavior changes without a Rust type-system signal.
- Lane forms use narrow compile-time immediate ranges: `0..=3` for `f32`, `0..=1` for `f64`. Invalid constants should fail at compile time via `static_assert_range!`.
- Reduction wrappers collapse vector state into Rust scalars and pass predicates to LLVM reductions. Behavior for empty predicates or inactive lanes is determined by the target intrinsic semantics and not reimplemented here.
- The generated `assert_instr` attributes are valuable but can be brittle when LLVM instruction selection changes while preserving semantics.

## Unresolved Cross-Chunk References

- The beginning of the file contains imports, type definitions, helper traits, feature gates, and generation context not visible in this chunk.
- Previous lines define the missing start of the `svmad_s8` family, including `svmad_s8_m` and probably `svmad_n_s8_m`/`svmad_s8_x` wrappers used by this chunk.
- Later lines complete `svnmad_f64_z` and continue into subsequent generated intrinsic families.
- Implementations of `svdup_n_*`, `svsel_*`, `sve_into`, signed/unsigned reinterpretation methods, and `static_assert_range!` must be researched in other chunks or modules to fully validate safety and typing.
- Backend definitions for all `llvm.aarch64.sve.*` names are outside the Rust source and must be validated against LLVM/Arm SVE intrinsic contracts.


### chunk_77c68dc48003_0007 lines 29515-35073

# Chunk Research: chunk_77c68dc48003_0007

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 29515-35073

## Scope

This chunk is a generated section of AArch64 SVE intrinsic wrappers. It starts on the test-instruction attribute for `svnmad_f64_z`, covers floating negated multiply-add/subtract wrappers, predicate and bitwise helpers, prefetch wrappers, predicate tests and constructors, saturating arithmetic and vector-length-count increment/decrement helpers, reciprocal estimate helpers, and the beginning of the large `svreinterpret_*_*` family. The final line is inside `svreinterpret_u32_s16`, so the following reinterpret wrappers continue in the next chunk.

Every public wrapper is annotated with `#[inline]`, `#[target_feature(enable = "sve")]`, and `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most wrappers also carry generated Arm documentation links and, under tests, `assert_instr(...)` expectations tying the Rust wrapper to the desired SVE instruction mnemonic.

## APIs

Visible public API families:

- Floating negated fused operations: `svnmad_f64_z` and `svnmad_n_f64_z`, then complete `svnmla_*`/`svnmls_*`/`svnmsb_*` groups for `f32` and `f64`, with `_m`, `_x`, `_z`, and scalar `_n_*` variants where applicable.
- Predicate/bitwise helpers: `svnor_b_z`, `svnot_b_z`, `svnot_{s,u}{8,16,32,64}_{m,x,z}`, `svorn_b_z`, `svorr_b_z`, `svorr_{s,u}{8,16,32,64}_{m,x,z}`, and scalar-operand `svorr_n_*` variants.
- OR reductions: `svorv_{s,u}{8,16,32,64}` returning scalar integer values.
- Predicate generation and traversal: `svpfalse_b`, `svpfirst_b`, `svpnext_b{8,16,32,64}`, `svptest_{any,first,last}`, `svptrue_b{8,16,32,64}`, and `svptrue_pat_b{8,16,32,64}`.
- Prefetch APIs: unsafe `svprf{b,h,w,d}` base-pointer prefetches, gather prefetches with signed/unsigned 32-bit and 64-bit offsets or indexes, base-vector gather forms, base-vector plus scalar offset/index forms, and `svprf{b,h,w,d}_vnum` helpers.
- Saturating arithmetic: `svqadd_{s,u}{8,16,32,64}`, scalar `svqadd_n_*`, `svqsub_{s,u}{8,16,32,64}`, and scalar `svqsub_n_*`.
- Saturating vector-length count helpers: `svqdec*` and `svqinc*` scalar forms for `b/h/w/d` element sizes over `i32`, `i64`, `u32`, and `u64`; pattern forms with `PATTERN: svpattern`; vector forms such as `svqdech_s16`, `svqdecw_s32`, `svqdecd_s64`, and unsigned equivalents; predicate-count forms `svqdecp_*` and `svqincp_*`.
- Bit reversal and reciprocal estimates: `svrbit_{s,u}{8,16,32,64}_{m,x,z}`, `svrdffr`, `svrdffr_z`, `svrecpe_{f32,f64}`, `svrecps_{f32,f64}`, and `svrecpx_{f32,f64}_{m,x,z}`.
- Reinterpretation wrappers from line 34408 onward: visible target families include `svreinterpret_f32_*`, `svreinterpret_f64_*`, `svreinterpret_s8_*`, `svreinterpret_s16_*`, `svreinterpret_s32_*`, `svreinterpret_s64_*`, `svreinterpret_u8_*`, `svreinterpret_u16_*`, and the first four `svreinterpret_u32_*` variants through `svreinterpret_u32_s16`.

Most APIs are safe public functions because they model CPU operations on SVE vector/predicate values. The prefetch families are explicitly `pub unsafe fn` because their docs require pointer-offset safety for each active lane, and base-vector gather forms additionally warn that lane addresses lack pointer provenance.

## Control Flow

The local control flow is deliberately shallow and generated:

1. Direct intrinsic wrappers declare an `unsafe extern "unadjusted"` block for one LLVM AArch64 SVE intrinsic, convert generic `svbool_t` predicates to lane-width-specific predicate types with `.sve_into()` where needed, call the LLVM intrinsic, then convert the result back if needed.
2. `_n_*` scalar variants duplicate the scalar operand with `svdup_n_*` and delegate to the vector form.
3. `_x` variants generally delegate to `_m` forms, preserving inactive lanes according to the underlying operation semantics.
4. `_z` variants synthesize zeroing by selecting the active source with `svsel_*` against a zero vector, then call the `_m` form. For unary operations such as `svnot_*_z`, the zero value is passed as the inactive result.
5. Unsigned integer wrappers frequently reuse signed LLVM intrinsic forms by calling `.as_signed()` on inputs and `.as_unsigned()` on results.
6. Prefetch wrappers either call LLVM prefetch intrinsics directly or adapt arguments: unsigned 32-bit gather values are passed through `.as_signed()`, base-vector forms pass a zero scalar index, and `_index` forms scale the scalar index with `unchecked_shl(1)`, `unchecked_shl(2)`, or `unchecked_shl(3)` for halfword, word, or doubleword units.
7. `svprf*_vnum` helpers compute a vector-length-relative address with `base.offset(svcnt{b,h,w,d}() as isize * vnum as isize)` and delegate to the corresponding base prefetch wrapper.
8. Const-generic `svqdec*` and `svqinc*` forms use `static_assert_range!(IMM_FACTOR, 1..=16)` before calling LLVM intrinsics or delegating to pattern forms.
9. Reinterpretation wrappers are all single-expression transmute wrappers over `crate::intrinsics::transmute_unchecked`.

There is no branching, looping, allocation, I/O, or mutable global state in this chunk.

## State And Data

No local state is stored. The only state-like inputs are SVE vector and predicate values supplied by callers, const-generic operands such as `OP: svprfop`, `PATTERN: svpattern`, and `IMM_FACTOR`, and raw pointers or address-vector inputs for the unsafe prefetch APIs.

The generated wrappers depend on SVE's scalable vector ABI. Predicate widths are represented with types such as `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, and `svbool16_t`; numeric vectors use `svint*_t`, `svuint*_t`, and `svfloat*_t`. The wrappers preserve inactive-lane semantics through the suffix convention used across the file: `_m` for merge/inactive operand, `_x` for don't-care inactive lanes as implemented by delegation, and `_z` for zeroing.

## Dependencies

Important dependencies visible from this chunk:

- LLVM AArch64 SVE intrinsic symbols named in `link_name`, including `llvm.aarch64.sve.fnmla`, `fnmls`, `fnmsb`, `nor.z`, `not`, `orn.z`, `orr`, `orv`, `pfirst`, `pnext`, `prf`, gather prefetch families, `ptest`, `ptrue`, `sqadd`, `uqadd`, `sqdec*`, `uqdec*`, `sqinc*`, `uqinc*`, `sqsub`, `uqsub`, `rbit`, `rdffr.z`, `frecpe`, `frecps`, and `frecpx`.
- Wrapper types and conversion traits/methods defined elsewhere in the SVE module: `svbool_t`, lane-specific predicate aliases, `svint*_t`, `svuint*_t`, `svfloat*_t`, `.sve_into()`, `.as_signed()`, and `.as_unsigned()`.
- Helper intrinsics and macros defined outside this chunk: `svdup_n_*`, `svsel_*`, `svcnt{b,h,w,d}`, `static_assert_range!`, and `crate::intrinsics::transmute_unchecked`.
- Public enum/const-generic types `svpattern` and `svprfop`.
- Test-only infrastructure for `#[cfg_attr(test, assert_instr(...))]`.
- Rust target feature gating for `sve`; callers must compile for AArch64 SVE or use target-feature-aware dispatch.

## Risks

- LLVM link names are part of the wrapper's ABI contract with rustc/LLVM. Typographical mistakes are easy in generated code and can silently route a wrapper to the wrong intrinsic shape; this chunk even contains `nvx16i1` spelling in the `svorn_b_z`/`svorr_b_z` link names, which should be verified against the generator or existing build coverage.
- Predicate conversion width must match the vector element size. A wrong `svbool{2,4,8,16}_t` conversion would miscompile active-lane behavior even though Rust types still line up at the wrapper boundary.
- `_z` wrappers depend on `svsel_*` and `svdup_n_*` matching the documented zeroing semantics. This is especially important for fused floating operations where argument order is semantically meaningful.
- Unsafe prefetch wrappers expose pointer arithmetic obligations to callers. The `_vnum` helpers call `pointer::offset` after scaling by runtime vector length; overflow or out-of-object addressing would violate the documented safety preconditions.
- Base-vector gather prefetches explicitly use integer-like addresses without provenance. They are unsafe and semantically closer to exposed-address pointer reconstruction than ordinary Rust references.
- Scalar index forms use `unchecked_shl` for element-size scaling. The shift counts are fixed and small, but the resulting `i64` may still overflow before reaching the intrinsic if callers supply large indexes; safety and architecture semantics are not enforced locally.
- `static_assert_range!(IMM_FACTOR, 1..=16)` is critical for immediate operands accepted by SVE count instructions. If the macro behavior changes or a wrapper misses the assertion, invalid immediates could reach codegen.
- Reinterpret wrappers rely on `transmute_unchecked` between scalable vector types. Correctness depends on all participating SVE vector types having compatible scalable layouts and on the generator keeping source and destination type names aligned.
- This is generated unstable API surface. Manual edits would be fragile because many wrappers follow repeated naming, documentation, `assert_instr`, predicate-width, and LLVM-name conventions.

## Unresolved Cross-Chunk References

- The chunk starts at line 29515 on an attribute for `svnmad_f64_z`; the documentation and preceding `svnmad_*` variants begin before this range.
- `svnmad_f64_z` delegates to `svnmad_f64_m`, which is defined before this chunk.
- Many helper wrappers used here, including `svdup_n_*`, `svsel_*`, `svcnt*`, conversion helpers, type aliases, and `static_assert_range!`, are defined outside this chunk.
- The reinterpret family continues after line 35073 with `svreinterpret_u32_s32`, `svreinterpret_u32_s64`, and later unsigned target/source combinations.
- The source file is generated; the generator/templates that produce these wrappers are outside this chunk and are needed to assess whether repeated spelling patterns, safety docs, and `assert_instr` annotations are authoritative.


### chunk_ff2087b2ab96_0008 lines 35074-40227

# Chunk Research: chunk_ff2087b2ab96_0008

Source: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`

Line range: 35074-40227

## Scope

This chunk covers a generated block of AArch64 SVE Rust intrinsics. It begins in the middle of the `svreinterpret_u32_*` family and ends in the middle of the `svst3_vnum_*` family. The exposed APIs are all `#[inline]`, gated by `#[target_feature(enable = "sve")]`, and marked `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`. Most functions also carry `#[cfg_attr(test, assert_instr(...))]` assertions that bind them to the expected AArch64/SVE instruction mnemonic during codegen tests.

The chunk falls into these API groups:

- Reinterpret wrappers: `svreinterpret_u32_*` and `svreinterpret_u64_*`.
- Reverse and byte/halfword/word reverse wrappers: `svrev*`, `svrevb_*`, `svrevh_*`, `svrevw_*`.
- Floating-point rounding wrappers: `svrinta`, `svrinti`, `svrintm`, `svrintn`, `svrintp`, `svrintx`, and `svrintz`.
- Reciprocal square-root estimate/step wrappers: `svrsqrte_*` and `svrsqrts_*`.
- Floating-point scale wrappers: `svscale_*` and scalar-immediate `svscale_n_*`.
- Predicate select wrappers: `svsel_*`.
- Tuple mutation helpers: `svset2_*`, `svset3_*`, `svset4_*`.
- First-fault register side-effect operation: `svsetffr`.
- Splice and square-root wrappers: `svsplice_*`, `svsqrt_*`.
- Store operations: contiguous `svst1_*`, scatter `svst1_scatter_*`, narrow stores `svst1b/h/w_*`, vnum stores, two-vector tuple stores `svst2_*`, and the beginning of three-vector tuple stores `svst3_*` / `svst3_vnum_*`.

## APIs and Behavior

### Reinterpret APIs

Lines 35074-35200 continue the generated reinterpret matrix:

- `svreinterpret_u32_s32`, `svreinterpret_u32_s64`, `svreinterpret_u32_u8`, `svreinterpret_u32_u16`, `svreinterpret_u32_u32`, `svreinterpret_u32_u64`.
- `svreinterpret_u64_f32`, `svreinterpret_u64_f64`, `svreinterpret_u64_s8`, `svreinterpret_u64_s16`, `svreinterpret_u64_s32`, `svreinterpret_u64_s64`, `svreinterpret_u64_u8`, `svreinterpret_u64_u16`, `svreinterpret_u64_u32`, `svreinterpret_u64_u64`.

Each wrapper returns a differently typed SVE vector via `unsafe { crate::intrinsics::transmute_unchecked(op) }`. There is no runtime control flow or data conversion; the API only reinterprets the scalable vector bit pattern.

Cross-chunk note: the range starts after `svreinterpret_u32_f64`, `svreinterpret_u32_s8`, and `svreinterpret_u32_s16`; those preceding variants are outside this chunk.

### Reverse APIs

Lines 35209-35366 define:

- Predicate reverse wrappers: `svrev_b8`, `svrev_b16`, `svrev_b32`, `svrev_b64`.
- Vector reverse wrappers for `f32`, `f64`, signed integer, and unsigned integer vectors.

The direct signed/float/predicate implementations declare local `unsafe extern "unadjusted"` LLVM symbols such as `llvm.vector.reverse.nxv4f32` or `llvm.vector.reverse.nxv16i8`. Predicate granularities other than B8 convert `svbool_t` through `sve_into()` to the narrower predicate representation (`svbool8_t`, `svbool4_t`, `svbool2_t`) and convert back. Unsigned vector reverse wrappers delegate to the signed implementation through `as_signed()` and `as_unsigned()`.

### Reverse-Within-Element APIs

Lines 35375-35714 cover:

- `svrevb_*_{m,x,z}` for reversing bytes within 16-, 32-, and 64-bit elements.
- `svrevh_*_{m,x,z}` for reversing halfwords within 32- and 64-bit elements.
- `svrevw_*_{m,x,z}` for reversing words within 64-bit elements.

For each signed base implementation, the `_m` form calls an LLVM SVE intrinsic (`llvm.aarch64.sve.revb.*`, `revh.*`, or `revw.*`) with an inactive vector and a predicate converted to the correct lane width. The `_x` form delegates to `_m(op, pg, op)`, leaving inactive lanes unspecified in architectural terms but represented here by passing `op`. The `_z` form delegates to `_m(zero_vector, pg, op)` using `svdup_n_*`.

Unsigned variants do not declare their own LLVM symbols. They reinterpret via signed wrappers and cast back.

### Floating-Point Rounding APIs

Lines 35723-36148 define `_m`, `_x`, and `_z` forms for `f32` and `f64`:

- `svrinta`: round to nearest, ties away from zero.
- `svrinti`: round using current rounding mode, inexact.
- `svrintm`: round toward negative infinity.
- `svrintn`: round to nearest, ties to even.
- `svrintp`: round toward positive infinity.
- `svrintx`: round using current rounding mode, exact.
- `svrintz`: round toward zero.

The `_m` forms directly call LLVM symbols like `llvm.aarch64.sve.frintn.nxv4f32` with inactive vector, predicate, and operand. The `_x` and `_z` forms are thin delegations to `_m`: `_x` passes `op` as inactive, and `_z` passes a duplicated floating zero. Predicate conversion uses `svbool4_t` for `f32` lanes and `svbool2_t` for `f64` lanes.

These APIs are pure vector operations from Rust's perspective except that the exact/inexact/current-rounding-mode variants depend on floating-point environment semantics exposed by the target backend.

### Reciprocal Square Root and Scale APIs

Lines 36157-36209 define:

- `svrsqrte_f32`, `svrsqrte_f64`: reciprocal square-root estimate, using `llvm.aarch64.sve.frsqrte.x.*`.
- `svrsqrts_f32`, `svrsqrts_f64`: reciprocal square-root step, using `llvm.aarch64.sve.frsqrts.x.*`.

Lines 36221-36328 define `svscale_f32_*` and `svscale_f64_*`. The `_m` form calls `llvm.aarch64.sve.fscale.*` with a floating vector, integer exponent vector, and predicate. The scalar-operand forms `svscale_n_f32_*` and `svscale_n_f64_*` duplicate the scalar exponent with `svdup_n_s32` or `svdup_n_s64` and delegate to the vector form. The `_x` and `_z` variants again delegate through `_m`, with inactive lanes as `op1` or zeroed via `svdup_n_f*`.

### Select APIs

Lines 36337-36427 define `svsel_b`, `svsel_f32`, `svsel_f64`, `svsel_s8`, `svsel_s16`, `svsel_s32`, `svsel_s64`, `svsel_u8`, `svsel_u16`, `svsel_u32`, and `svsel_u64`.

These are implemented as calls to `simd_select_bitmask(pg, op1, op2)` inside an unsafe block. The predicate chooses lanes from `op1` where active and `op2` where inactive. Unlike many other wrappers in this chunk, these do not use local LLVM extern declarations.

### Tuple Setter APIs

Lines 36435-36696 define:

- `svset2_*<const IMM_INDEX: i32>` for two-vector tuples.
- `svset3_*<const IMM_INDEX: i32>` for three-vector tuples.
- `svset4_*<const IMM_INDEX: i32>` for four-vector tuples.

Each function delegates to tuple methods like `tuple.set::<IMM_INDEX>(x)`. The const generic index is a compile-time immediate lane in the tuple, not a runtime branch. The chunk does not include the tuple type or `set` method definitions; those are cross-file/cross-chunk dependencies.

### First-Fault Register and Splice APIs

Line 36706 defines `svsetffr()`, which calls `llvm.aarch64.sve.setffr`. This function is not marked `unsafe`, but it has architectural state side effects: it sets the SVE first-fault register.

Lines 36719-36824 define `svsplice_*` for `f32`, `f64`, signed integers, and unsigned integers. The signed/float implementations call `llvm.aarch64.sve.splice.*`; unsigned wrappers delegate through signed casts. Predicate conversion tracks element width.

### Square Root APIs

Lines 36833-36886 define `svsqrt_f32_{m,x,z}` and `svsqrt_f64_{m,x,z}`. The `_m` forms call `llvm.aarch64.sve.fsqrt.*`; `_x` delegates with `op` as inactive, and `_z` delegates with zero inactive lanes.

### Store APIs

Lines 36898-40227 are unsafe store APIs. Their public safety docs consistently state pointer/provenance and dereference requirements for active lanes governed by `pg`. These functions are where the chunk's largest safety surface lives.

Contiguous `svst1_*` stores:

- `svst1_f32`, `svst1_f64`, `svst1_s8`, `svst1_s16`, `svst1_s32`, `svst1_s64` call direct LLVM symbols `llvm.aarch64.sve.st1.*`.
- Unsigned variants `svst1_u8`, `svst1_u16`, `svst1_u32`, `svst1_u64` delegate to signed variants with pointer/data casts.

Scatter full-width stores:

- Index forms include signed and unsigned 32-bit or 64-bit vector indices: `svst1_scatter_s32index_*`, `svst1_scatter_s64index_*`, `svst1_scatter_u32index_*`, `svst1_scatter_u64index_*`.
- Offset forms include signed and unsigned byte offsets: `svst1_scatter_s32offset_*`, `svst1_scatter_s64offset_*`, `svst1_scatter_u32offset_*`, `svst1_scatter_u64offset_*`.
- Base-vector forms use `bases: svuint32_t` or `bases: svuint64_t` as lane-wise addresses: `svst1_scatter_u32base_*`, `svst1_scatter_u64base_*`, plus scalar `index` or `offset` variants.

The signed/float base implementations declare LLVM scatter symbols. Several unsigned versions delegate through signed data and/or signed pointer conversions. Pointer-base scatter forms use `base.as_ptr()` when passing a raw base to LLVM. Base-vector forms document that the address values lack Rust provenance and are similar to exposed-provenance pointer reconstruction.

Vector-number stores:

- `svst1_vnum_*` store one vector at `base.offset(svcnt*() as isize * vnum as isize)`.
- The element count helper is selected by element width: `svcntb`, `svcnth`, `svcntw`, or `svcntd`.

Narrow stores:

- `svst1b_*`, `svst1h_*`, and `svst1w_*` store only byte, halfword, or word portions of wider lane values.
- These include direct contiguous narrow stores, scatter offset/index forms, base-vector forms, and vnum forms.
- Narrow unsigned wrappers commonly delegate to signed equivalents by casting data and base pointers.

Tuple stores:

- `svst2_*` stores two-vector tuples by extracting elements via `svget2_*::<0>` and `svget2_*::<1>` and passing both vectors to `llvm.aarch64.sve.st2.*`.
- `svst2_vnum_*` adjusts the base pointer by `VL * vnum` using `svcnt*()` and delegates to `svst2_*`.
- `svst3_*` begins at line 39915 and stores three-vector tuples by extracting `svget3_*::<0..2>` and calling `llvm.aarch64.sve.st3.*`.
- `svst3_vnum_*` begins at line 40125. This chunk includes variants through `svst3_vnum_u32`; `svst3_vnum_u64` starts after this chunk.

## Control Flow Patterns

The generated control flow is intentionally shallow:

- Direct wrappers declare a local `unsafe extern "unadjusted"` function and immediately call it.
- `_x`, `_z`, `_n`, and unsigned wrappers are one-line delegations to canonical vector/signed `_m` implementations.
- Predicate type adaptation is handled by `pg.sve_into()` where LLVM expects `svbool8_t`, `svbool4_t`, or `svbool2_t`.
- Unsigned integer operations frequently reuse signed intrinsics with `as_signed()` and `as_unsigned()`.
- Scalar exponent variants duplicate scalars into SVE vectors via `svdup_n_*`.
- Tuple stores and setters use const-generic accessors/mutators rather than runtime indexing.
- Vnum stores calculate a shifted pointer from the runtime vector length and then call the non-vnum store.

There are no loops, match statements, or dynamic dispatch in this chunk. Runtime behavior is delegated almost entirely to LLVM intrinsics and target instructions.

## State and Side Effects

Most non-store wrappers are pure vector transformations at the Rust API level, subject to target floating-point behavior and SVE lane-length semantics. Important state and side effects include:

- `svsetffr()` mutates the architectural first-fault register.
- All `svst*` APIs perform memory writes for active predicate lanes and are therefore `unsafe`.
- Scatter stores can write non-contiguous addresses and may alias each other lane-to-lane; Rust does not validate address uniqueness.
- Base-vector scatter APIs treat integer lanes as addresses and explicitly lack Rust pointer provenance.
- Vnum stores depend on runtime scalable vector length via `svcntb`, `svcnth`, `svcntw`, or `svcntd`.
- Rounding APIs that use current rounding mode or exact/inexact behavior depend on target floating-point mode semantics as lowered by LLVM.

## Dependencies

Internal dependencies visible in this chunk:

- SVE vector and predicate types: `svbool_t`, `svbool2_t`, `svbool4_t`, `svbool8_t`, `svfloat32_t`, `svfloat64_t`, `svint*_t`, `svuint*_t`, and tuple types `sv* x2_t`, `sv* x3_t`, `sv* x4_t`.
- Conversion helpers and traits/methods: `sve_into()`, `as_signed()`, `as_unsigned()`, pointer `as_signed()`, tuple `as_signed()`, and tuple `set::<IMM_INDEX>()`.
- Duplication helpers: `svdup_n_f32`, `svdup_n_f64`, `svdup_n_s32`, `svdup_n_s64`, plus zero duplicators for integer and float element types.
- Selection helper: `simd_select_bitmask`.
- Tuple extraction helpers: `svget2_*::<N>` and `svget3_*::<N>`.
- Runtime vector-length helpers: `svcntb`, `svcnth`, `svcntw`, `svcntd`.
- Rust raw pointer methods: `offset` and pointer conversion helpers.
- Compiler intrinsic: `crate::intrinsics::transmute_unchecked`.
- LLVM intrinsic link names under `llvm.vector.reverse.*` and `llvm.aarch64.sve.*`.

External dependencies not defined in this chunk include the SVE type definitions, conversion trait implementations, tuple accessors, `simd_select_bitmask`, `svdup_n_*`, `svcnt*`, and most adjacent generated variants.

## Risks and Correctness Concerns

- The reinterpret functions rely on `transmute_unchecked` between scalable vector types. Correctness depends on all involved SVE vector representations being ABI-compatible for bit reinterpretation.
- Predicate conversions must match element granularity exactly. A wrong `svbool*_t` type would produce incorrect lane masking or backend type mismatch.
- Many unsigned wrappers reuse signed implementations. This is correct for bitwise-preserving operations and stores, but any future semantic operation added in this pattern would need review for signedness-sensitive behavior.
- `_x` forms delegate by passing the operand as inactive lanes. This matches the generated convention here, but consumers must not assume inactive lanes have a semantically meaningful preserved value beyond the intrinsic contract.
- Store wrappers are unsafe but do not perform runtime pointer checks. Active lanes require valid writable memory, proper alignment when required by the target, and valid offset/provenance behavior.
- `base.offset(svcnt*() as isize * vnum as isize)` can overflow `isize` or violate `pointer::offset` requirements if callers pass invalid `vnum` or insufficient allocation bounds.
- Scatter APIs can compute invalid addresses from base plus index/offset vectors, and base-vector scatter APIs use address integers without Rust provenance. These are explicitly documented but remain a high-risk API surface.
- Lane-wise scatter stores may target the same address more than once. The chunk does not define ordering guarantees for duplicate active target addresses.
- The local `unsafe extern "unadjusted"` declarations are tightly coupled to LLVM intrinsic names and scalable vector signatures. Backend renames or signature changes would break codegen.
- `svsetffr()` exposes an architectural side effect through a safe function; its safety is architectural rather than memory-unsafe, but it can affect later first-faulting operations outside this chunk.

## Unresolved Cross-Chunk References

- The chunk starts after earlier `svreinterpret_u32_*` variants, so the full reinterpret matrix must be completed by the preceding chunk.
- The chunk ends before `svst3_vnum_u64` and all `svst4_*` APIs that immediately follow, so tuple-store coverage is incomplete at this boundary.
- Definitions for SVE vector types, predicate aliases, tuple types, and conversion helpers are outside this chunk.
- Implementations of `svdup_n_*`, `svcnt*`, `svget2_*`, `svget3_*`, and tuple `set` are outside this chunk.
- The safety docs refer to Rust pointer APIs and exposed provenance concepts whose normative behavior is outside this generated file.
- Test behavior depends on `assert_instr` infrastructure and target-specific LLVM lowering outside this chunk.

## Summary

This chunk is generated binding code from the SVE intrinsic surface. The non-memory APIs are mostly single-instruction wrappers or simple delegations among `_m`, `_x`, `_z`, scalar, signed, and unsigned forms. The memory APIs from `svst1` through partial `svst3` form the main safety-critical surface: they expose contiguous, scatter, narrow, vnum, and tuple stores while relying on caller-provided pointer validity, predicate masking, runtime vector-length arithmetic, and LLVM SVE intrinsic lowering.


### chunk_30e6f40068c4_0009 lines 40228-44957

# Chunk Research: chunk_30e6f40068c4_0009

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/sve/generated.rs`
Line range: 40228-44957

## Scope And Role

This chunk is the final segment of the generated AArch64 SVE intrinsic wrapper file. It begins inside the documentation block for `svst3_vnum_u64`, then completes the remaining generated wrappers through the file end at `svzip2q_u64`.

The code is almost entirely public Rust API surface for unstable `stdarch_aarch64_sve` intrinsics. Each wrapper is annotated with `#[inline]`, `#[target_feature(enable = "...")]`, `#[unstable(feature = "stdarch_aarch64_sve", issue = "145052")]`, and often `#[cfg_attr(test, assert_instr(...))]`. Most wrappers bind a local `unsafe extern "unadjusted"` declaration to an LLVM SVE intrinsic using `#[cfg_attr(target_arch = "aarch64", link_name = "...")]`, then call it inside a small safe or unsafe Rust facade.

## APIs Covered

Store APIs:

- `svst3_vnum_u64` closes the preceding three-vector store family by scaling `vnum` with `svcntd()` and delegating to `svst3_u64`.
- `svst4_{f32,f64,s8,s16,s32,s64}` store four-vector tuple data to memory using LLVM `st4` intrinsics. The wrappers extract tuple lanes with `svget4_*::<0..3>`.
- `svst4_{u8,u16,u32,u64}` delegate to signed store wrappers using `base.as_signed()` and `data.as_signed()`.
- `svst4_vnum_*` variants compute `base.offset(svcnt{b,h,w,d}() as isize * vnum as isize)` before delegating to the non-`vnum` store.
- `svstnt1_{f32,f64,s8,s16,s32,s64}` provide non-temporal single-vector stores via LLVM `stnt1` intrinsics.
- `svstnt1_{u8,u16,u32,u64}` delegate through signed equivalents.
- `svstnt1_vnum_*` variants add vector-length-scaled pointer offsets before calling the base non-temporal store.

Arithmetic APIs:

- `svsub_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}_{m,x,z}` and `_n_` scalar forms implement predicated subtract. Float and signed integer `_m` wrappers call LLVM `fsub` or `sub`. `_n_` variants duplicate scalars with `svdup_n_*`. `_x` variants delegate to `_m`. `_z` variants zero inactive `op1` lanes via `svsel_*`.
- Unsigned `svsub_u*` wrappers reinterpret through signed vectors with `.as_signed()` and `.as_unsigned()`.
- `svsubr_*` mirrors `svsub_*` for reversed subtraction, using LLVM `fsubr`/`subr` or signed delegation for unsigned forms.

I8MM dot/matrix APIs:

- `svsudot_lane_s32<const IMM_INDEX: i32>` implements signed-by-unsigned dot product lane form, guarded by `static_assert_range!(IMM_INDEX, 0..=3)`, with `target_feature(enable = "sve,i8mm")`.
- `svsudot_s32` swaps operands and delegates to `svusdot_s32`; `svsudot_n_s32` duplicates a scalar `u8`.
- `svusdot_lane_s32`, `svusdot_s32`, and `svusdot_n_s32` implement unsigned-by-signed dot products with `i8mm`.
- `svusmmla_s32` wraps unsigned-by-signed matrix multiply-accumulate.

Table and trigonometric helper APIs:

- `svtbl_{f32,f64,s8,s16,s32,s64}` wrap single-vector table lookup through LLVM `tbl`; unsigned variants delegate through signed forms.
- `svtmad_{f32,f64}<const IMM3: i32>` wrap trigonometric multiply-add coefficient intrinsics with `static_assert_range!(IMM3, 0..=7)`.
- `svtsmul_{f32,f64}` and `svtssel_{f32,f64}` wrap trigonometric starting/select coefficient intrinsics and reinterpret unsigned index/control vectors as signed values for LLVM.

Permutation APIs:

- `svtrn1_*` and `svtrn2_*` interleave even or odd elements for predicate, float, signed integer, and unsigned integer vectors.
- `svtrn1q_*` and `svtrn2q_*` perform quadword interleave forms and require `target_feature(enable = "sve,f64mm")`.
- `svuzp1_*`/`svuzp2_*` concatenate even/odd elements, with `q` variants requiring `sve,f64mm`.
- `svzip1_*`/`svzip2_*` interleave low/high halves, with `q` variants requiring `sve,f64mm`.
- Predicate-width variants such as `_b16`, `_b32`, and `_b64` call narrower `svbool{8,4,2}_t` LLVM intrinsics and convert with `.sve_into()`.

Predicate and state APIs:

- `svwhilele_b{8,16,32,64}_{s32,s64,u32,u64}` and `svwhilelt_b{8,16,32,64}_{s32,s64,u32,u64}` create loop predicates. Signed forms bind `whilele`/`whilelt`; unsigned forms bind `whilels`/`whilelo` and reinterpret scalars with `.as_signed()`.
- `svwrffr` writes a predicate to the SVE first-fault register through LLVM `wrffr`.

Undef APIs:

- `svundef_{f32,f64,s8,s16,s32,s64,u8,u16,u32,u64}` and tuple forms `svundef2_*`, `svundef3_*`, `svundef4_*` are unsafe APIs documented as creating uninitialized values. In this generated Rust implementation they return zero-filled values via `svdup_n_*` and `svcreate{2,3,4}_*`, preserving the API shape while avoiding direct uninitialized construction in the wrapper body.

## Control Flow

Control flow is intentionally shallow and generated:

- Direct LLVM wrappers define a local extern function and immediately call it.
- Delegating wrappers normalize unsigned types to signed storage/arithmetic/permutation forms with `.as_signed()`/`.as_unsigned()`.
- Scalar `_n_` forms call vector forms after `svdup_n_*`.
- `_x` predicated arithmetic forms are aliases of `_m` in this chunk.
- `_z` predicated arithmetic forms select zero for inactive `op1` lanes before calling `_m`.
- `vnum` store forms compute a vector-length-scaled pointer offset and then call the corresponding non-`vnum` store.
- Immediate-operand forms perform compile-time range validation with `static_assert_range!` before passing the const value to LLVM.

There are no loops or branches in the Rust code itself. Dynamic behavior is delegated to SVE instructions selected by LLVM intrinsics and controlled by predicates, immediate constants, and target features.

## State And Side Effects

The main stateful side effects are memory and architectural state:

- Store wrappers write to memory at `base` or at a vector-length-scaled offset from `base`, for lanes active under `pg`.
- Non-temporal stores have explicitly documented memory-ordering caveats and may require barriers in caller code.
- `svwrffr` mutates the architectural first-fault register.
- `svwhile*` functions produce predicate masks but do not mutate Rust-visible state.
- Arithmetic, table, trigonometric, undef, and permutation wrappers return vector values without Rust-visible side effects, aside from executing target-specific instructions.

Unsafe boundaries are concentrated around pointer-based stores, uninitialized-value APIs, and calls to LLVM intrinsics. Some public wrappers are safe even though they use internal unsafe extern calls; safety is justified by the intrinsic being a pure vector operation or a state operation without Rust memory safety preconditions.

## Dependencies

This chunk depends on definitions and helper APIs from earlier in the same module or sibling generated/type modules:

- SVE vector and predicate types: `svbool_t`, `svbool{2,4,8}_t`, `svfloat*_t`, `svint*_t`, `svuint*_t`, and tuple types such as `svuint64x3_t` and `svfloat32x4_t`.
- Tuple extraction/creation helpers: `svget4_*`, `svcreate2_*`, `svcreate3_*`, `svcreate4_*`.
- Scalar duplication and zero constructors: `svdup_n_*`.
- Predicate/data selection helpers: `svsel_*`.
- Vector-length counters: `svcntb`, `svcnth`, `svcntw`, `svcntd`.
- Conversion traits or inherent methods: `.sve_into()`, `.as_signed()`, `.as_unsigned()`.
- Compile-time immediate validation macro `static_assert_range!`.
- LLVM AArch64 SVE intrinsic symbols under `llvm.aarch64.sve.*`.
- Test-only `assert_instr` infrastructure for expected instruction mnemonics.

Target-feature dependencies are visible in attributes:

- Most APIs require `sve`.
- Dot/matrix i8 APIs require `sve,i8mm`.
- Quadword permutation forms require `sve,f64mm`.

## Risks And Invariants

- Pointer safety is caller-owned for all store APIs. `vnum` offset calculation multiplies a runtime vector length by a signed `i64`, casts to `isize`, and calls `pointer::offset`; callers must ensure resulting addresses are in bounds and aligned for all active lanes.
- Non-temporal store wrappers expose architectural memory-ordering behavior that Rust's type system does not encode; callers may need explicit barriers.
- Predicate conversions must match element width exactly. The generated use of `svbool_t` versus `svbool{8,4,2}_t` is a key invariant for correct LLVM intrinsic signatures.
- Unsigned wrappers reuse signed LLVM forms extensively. This is sound only for operations where bit-pattern reinterpretation has the same instruction semantics; generated names and `assert_instr` checks are important guardrails.
- Immediate APIs rely on `static_assert_range!`; incorrect ranges would compile to invalid instruction encodings.
- `svundef*` documentation says uninitialized, but implementations return zeros. This mismatch is likely intentional for Rust soundness/codegen compatibility, but cross-file consumers may expect only the documented semantic contract rather than zero initialization.
- Safe wrappers around `unsafe extern "unadjusted"` depend on correct LLVM intrinsic signatures and ABI assumptions. Signature drift in LLVM or type definitions would be high risk.
- This is generated code; manual edits risk breaking consistency across type families and instruction mnemonics.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `svst3_vnum_u64` documentation block; the beginning of the `svst3_vnum_*` family and `svst3_u64` are in the preceding chunk.
- Many helper functions used here are defined earlier in `generated.rs`, including `svdup_n_*`, `svsel_*`, `svcnt*`, `svget4_*`, `svcreate*`, and signed base wrappers that unsigned APIs delegate to.
- Type aliases/newtypes, conversion methods, target-feature gating conventions, and `static_assert_range!` are outside this line range.
- The generator that produced this file is not visible in this chunk; any systemic naming/signature decisions must be reconciled with generation logic elsewhere.
- This chunk ends at the physical end of `generated.rs`, so there are no forward references to later lines in this source file.


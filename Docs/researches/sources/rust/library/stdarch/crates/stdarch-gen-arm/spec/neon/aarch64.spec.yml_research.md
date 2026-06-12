# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/aarch64.spec.yml

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b2a3973bca17_0001: lines 1-8133
- chunk_433948fb0155_0002: lines 8134-14223

## Synthesized Findings

### chunk_b2a3973bca17_0001 lines 1-8133

# Chunk Research: chunk_b2a3973bca17_0001

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/aarch64.spec.yml`
Line range: 1-8133

## Scope

This chunk is the opening 8,133 lines of the AArch64 NEON YAML specification consumed by `stdarch-gen-arm`. It contains the top-level architecture configuration, shared YAML anchors for attributes and cfgs, and 411 visible intrinsic definition entries under `intrinsics:`. The chunk starts at the file header and ends in the middle of the `vqshrun_high_n_{neon_type[1]}` definition; the remainder of that intrinsic and all later AArch64 NEON definitions are outside this range.

The visible intrinsic families cover:

- Basic scalar/vector arithmetic and comparison: `vaddd`, `vabd`, `vceq`, `vtst`, `vabs`, `vcgt`, `vclt`, `vcle`, `vcge`, zero compares, absolute compares, `vsub`, `vdiv`, `vmul`, and `vfma`.
- Conversion and rounding: many `vcvt*` fixed/floating conversion forms, `vcvta`, `vcvtn`, `vcvtm`, `vcvtp`, high/narrow/widen FP conversions, scalar `f16` conversions, and `vrnd*` rounding forms.
- Duplication, extraction, high-half, widening, narrowing, and pairwise/reduction operations: `vdup*`, `vext`, `vaddv`, `vaddlv`, `vsubw_high`, `vsubl_high`, `vmovl_high`, `vpadd`, `vpmax`, `vpmin`, `vmax*`, and `vmin*`.
- Load/store tuple intrinsics: visible AArch64-only `vld1`, `vld2`, `vld3`, `vld4`, `vldap1`, `vstl1`, `vst1`, `vst2`, `vst3`, and `vst4` variants, including lane and duplicate forms.
- Crypto/extension feature families: SHA3 `veor3` and `vbcax`, AES-gated polynomial multiply/load-store variants, FCMA `vcadd`/`vcmla` variants, RDM `vqrdmlah`/`vqrdmlsh`, and many FP16/f16-gated definitions.
- Saturating arithmetic through the chunk tail: `vqadd`, `vqsub`, `vuqadd`, `vsqadd` begins after the chunk, `vqneg`, `vqdmull*`, `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqmovn*`, `vqmovun*`, `vqrdmulh`, `vqrshl`, `vqrshrn`, `vqrshrun`, `vqshl`, `vqshrn`, and the start of `vqshrun_high_n_*`.

## APIs And Generated Surface

This file is declarative input, not runtime Rust code. Each `- name:` block describes one intrinsic template that the generator expands across the listed `types` rows and wildcard substitutions. The exported API surface is therefore the generated functions in `crates/core_arch/src/<arch>/neon/generated.rs`, with signatures derived from these fields:

- `name`, `arguments`, `return_type`, and optional `static_defs` define Rust function names, parameter lists, return types, and const generic parameters such as `const N: i32` or `const LANE: i32`.
- `types` rows drive per-type expansion through wildcards such as `{type[0]}`, `{neon_type[1].no}`, `{neon_type[0].lane_nox}`, `{neon_type[1].N}`, and other suffix forms.
- `attr`, top-level `assert_instr`, and per-test `cfg_attr(... assert_instr ...)` generate Rust attributes, stability attributes, target-feature gates, cfg gates, and assembly assertion tests.
- `safety: safe` marks most arithmetic/conversion/comparison intrinsics safe. Load/store intrinsics with raw pointers use `safety: unsafe: [neon]`.
- `compose` defines generated function bodies using generator expressions such as `LLVMLink`, `FnCall`, `MethodCall`, `Let`, `Identifier`, `transmute`, arithmetic strings, and macro calls.

The top-level `arch_cfgs` declares this as an `aarch64` spec with target feature `neon` and LLVM prefix `llvm.aarch64.neon`. Several explicit `links` also target `arch: aarch64,arm64ec`, so the generated `extern`/link names are shared for normal AArch64 and ARM64EC where allowed.

## Control Flow

The generated control flow is mostly straight-line intrinsic wrappers:

1. The generator reads the global config and anchors.
2. For each intrinsic entry, it expands the Cartesian product of the `types` rows and any const-generic or wildcard-dependent suffixes.
3. It emits attributes from `attr` and instruction tests from `assert_instr` or `cfg_attr(... assert_instr ...)`.
4. It emits a body by evaluating the `compose` expression list in order. Earlier `LLVMLink` expressions create a private LLVM binding and set `{llvm_link}`; later `FnCall`s can call the generated binding or another generated intrinsic.
5. Const-generic lane/immediate variants usually begin with `static_assert!` or `static_assert_uimm_bits!`, then call a lower-level vector intrinsic, LLVM intrinsic, or a helper such as `vget*`, `vdup*`, `vcombine_*`, `vreinterpret*`, or `transmute`.

Several recurring body patterns are visible:

- Pure SIMD operations call Rust SIMD helpers such as `simd_eq`, `simd_ne`, `simd_gt`, `simd_le`, `simd_ge`, `simd_lt`, `simd_fabs`, `simd_cast`, `simd_trunc`, `simd_round`, `simd_floor`, `simd_ceil`, `simd_div`, `simd_add`, `simd_sub`, `simd_mul`, and `simd_fma`.
- Scalar AArch64 forms often duplicate inputs to vectors, call an existing vector intrinsic, then extract lane zero.
- Unsigned or polynomial variants frequently reuse signed implementations through `transmute` rather than linking a separate LLVM intrinsic.
- High-half operations use `vget_high_*`, then delegate to the non-high operation; high-narrow operations combine the existing low half with a newly narrowed high half via `vcombine_*`.
- Lane forms assert `LANE`, extract or duplicate a lane, and then call the scalar/vector base operation.
- Complex FCMA lane forms reinterpret FP vectors to integer lane groupings, duplicate lane pairs, reinterpret back, then call the base rotation-specific `vcmla`.
- Tuple load/store forms either call AArch64 LLVM lane/tuple intrinsics or use `read_unaligned`, `write_unaligned`, `deinterleaving_load!`, and `interleaving_store!` macros when the ABI shape does not map directly to one LLVM intrinsic.

There is no dynamic branching in this YAML chunk except through generator-time wildcard matching, target cfg attributes, static assertions, and type-row expansion.

## State And Configuration

The persistent state in this chunk is declarative generator state:

- Global target state: `arch_cfgs`, `auto_big_endian: true`, and `auto_llvm_sign_conversion: false`.
- Attribute anchors:
  - Stability: `neon-stable`, `neon-stable-fp16`, `aarch64-crc-stable`, `aarch64-stable-jscvt`.
  - Unstable features: `neon-unstable-fcma`, `neon-unstable-f16`, `neon-unstable-feat-lut`, `neon-unstable-feat-lrcpc3`, `neon-unstable-fp8`.
  - Target-feature gates: `neon-aes`, `neon-i8mm`, `neon-fp16`, `enable-fhm`, `enable-fcma`.
  - Cfg/test helpers: `target-not-arm64ec`, `msvc-disabled`, `test-is-arm`, endian cfg anchors, and `cfg-target-has-atomic-64`.
- Per-intrinsic generator state: `types` rows, const generic definitions, `substitutions` where present, `big_endian_inverse`, explicit LLVM link names, instruction assertions, and safety metadata.

`auto_big_endian: true` means the generator may add big-endian shuffles where possible. Individual intrinsics can also opt into `big_endian_inverse: true`, visible in pairwise and complex operations where lane order matters. `auto_llvm_sign_conversion: false` makes explicit signed/unsigned handling in this spec important; many unsigned variants manually link to signed LLVM machine types or transmute around signed implementations.

## Dependencies

This chunk depends on the `stdarch-gen-arm` generator and its spec grammar:

- `src/input.rs` handles `types`, predicate/n-variant expansion, and input rows.
- `src/intrinsic.rs` defines signatures, constraints, `LLVMLink`, generated LLVM link attributes, const generics, and wildcard-driven signature building.
- `src/expression.rs`, `src/wildcards.rs`, `src/wildstring.rs`, `src/fn_suffix.rs`, `src/typekinds.rs`, and `src/big_endian.rs` interpret `compose`, wildcard suffixes, type representations, and big-endian rewrites.
- `src/assert_instr.rs` and test-generation code consume `assert_instr` metadata.

The generated Rust depends on:

- Rust core architecture intrinsic support, including NEON type aliases such as `int8x16_t`, `float64x2_t`, `poly64x2_t`, tuple types such as `float64x2x4_t`, and scalar aliases such as `p64`, `p128`, and `f16`.
- Core SIMD/compiler intrinsics and macros including `simd_*`, `simd_shuffle!`, `static_assert!`, `static_assert_uimm_bits!`, `crate::core_arch::macros::{interleaving_store!, deinterleaving_load!, even, odd}`, `crate::ptr::read_unaligned`, and `core::ptr::write_unaligned`.
- LLVM AArch64 intrinsic names such as `llvm.aarch64.neon.fabd.*`, `llvm.aarch64.crypto.eor3*`, `llvm.aarch64.neon.fmulx.*`, `llvm.aarch64.neon.pmull64`, `llvm.aarch64.neon.vcmla.rot*.*`, `llvm.aarch64.neon.sqrdmlah.*`, and many saturating shift/narrowing links.
- Rust feature and target gates emitted from attributes: `neon_intrinsics`, `stdarch_neon_fp16`, `stdarch_neon_sha3`, `stdarch_neon_fcma`, `stdarch_neon_f16`, `rdm_intrinsics`, `neon`, `aes`, `sha3`, `fp16`, `fcma`, `rdm`, and `not(target_arch = "arm64ec")` for unsupported ARM64EC FP16/f16 cases.

## Risks And Edge Cases

- The chunk ends mid-definition at line 8133. Any analysis of the final visible `vqshrun_high_n_{neon_type[1]}` entry is incomplete without the next chunk.
- This spec relies heavily on wildcard expansion. A typo in a wildcard suffix, type-row index, or type-row arity can silently affect many generated variants or fail the generator far away from the visible YAML line.
- Const generic immediate and lane constraints are split between `static_defs`, generated `rustc_legacy_const_generics`, and body-level `static_assert!` calls. Missing or incorrect assertions would produce invalid lane/immediate wrappers or mismatched instruction tests.
- Several entries use explicit LLVM links with machine-type names. These are sensitive to LLVM intrinsic naming and signature changes, especially for scalar forms, unsigned wrappers using signed link signatures, and ARM64EC link sharing.
- `auto_llvm_sign_conversion: false` increases the burden on the spec to transmute or link unsigned variants correctly. Incorrect manual signed/unsigned handling could compile while producing the wrong ABI or instruction selection.
- Many FP16/f16 entries are gated with `target-not-arm64ec`; missing this gate on a related entry could expose an intrinsic on ARM64EC where the implementation is intentionally unsupported.
- Load/store intrinsics are unsafe pointer APIs. The spec marks them unsafe, but correctness depends on the generated safety docs and on helper macros preserving alignment, lane order, tuple layout, and endianness behavior.
- Some assertions are conditional on test and little-endian cfgs. Big-endian generation is enabled globally, but instruction assertions for high-half or lane forms are often only checked under little-endian tests, so BE-specific regressions may have weaker coverage.
- Several scalar wrappers depend on vector duplicate/extract semantics and `transmute` around scalar/vector types. These are compact but fragile if NEON type aliases, tuple layouts, or f16 representation rules change.
- Stability metadata is mixed across stable, newly stable FP16, unstable f16, unstable FCMA, and RDM stable entries. Feature attribute drift can accidentally expose unstable APIs or hide stable ones.
- `doc` strings are reused and sometimes imprecise, for example some min/max/pairwise entries still say "Floating-point add pairwise". This affects generated documentation quality even when code generation is correct.

## Unresolved Cross-Chunk References

- The `vqshrun_high_n_{neon_type[1]}` intrinsic starts at line 8127 and continues after line 8133. Its `static_defs`, `safety`, `types`, and `compose` body are outside this chunk.
- The rest of `aarch64.spec.yml` after line 8133 contains additional NEON families and may define later entries that visible definitions call by name.
- Many visible wrappers delegate to generated intrinsics from other parts of this same file or shared NEON specs, such as `vqadd_*`, `vqsub*`, `vmull_*`, `vld*`, `vst*`, `vdup*`, `vget*`, `vcombine_*`, `vreinterpret*`, `vqshrn_n_*`, and `vqrshrn_n_*`.
- The shared ARM NEON spec files and generator output path determine whether a called helper is generated locally, imported, or defined in another architecture-specific module.
- The exact generated Rust, tests, and LLVM extern blocks are produced by `stdarch-gen-arm`; they are not present in this YAML chunk and must be inspected in generated output or generator code for final behavior.


### chunk_433948fb0155_0002 lines 8134-14223

# Chunk Research: chunk_433948fb0155_0002

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/aarch64.spec.yml`
Line range: 8134-14223

## Scope

This chunk is the tail of the AArch64 NEON YAML specification used by `stdarch-gen-arm` to generate Rust ARM NEON intrinsic bindings. It begins mid-entry at the end of a high-half saturating shift/narrow definition and then defines a large set of scalar, vector, lane, table, crypto, conversion, reduction, load/store, and newer feature-gated AArch64 intrinsics through the end of the file.

The content is declarative YAML. Each top-level item describes one generated intrinsic family using a templated `name`, `doc`, `arguments`, `return_type`, attributes, type matrix, safety classification, and `compose` recipe. The compose recipes either lower directly to LLVM intrinsics via `LLVMLink`, expand through other generated NEON intrinsics, use portable SIMD operations/macros such as `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `simd_select`, and reductions, or use bit reinterpretation with `transmute`.

Major visible groups include:

- Reciprocal/square-root and rounding-related floating-point entries: `vsqrt`, `vrsqrts`, `vrecpe`, `vrecps`, `vrecpx`, `vrsqrte`, `vrnd32x`, `vrnd32z`, `vrnd64x`, and `vrnd64z`.
- Reinterpret, lane-copy, lane-set, combine, and extract helpers: `vreinterpret*`, `vcopy*`, `vcreate_f64`, `vset_lane_f64`, `vsetq_lane_f64`, `vget_high_f64`, `vget_low_f64`, `vcombine_f64`, and `vgetq_lane_f64`.
- Shift, narrow, insert, and saturating arithmetic families: `vrshl*`, `vrshr*`, `vrshrn_high*`, `vrsubhn_high*`, `vshl*`, `vshll_high*`, `vshrn_high*`, `vsli*`, `vsri*`, `vqabs*`, `vuqadd*`, `vsqadd*`, `vqshlu*`, `vslid_n_*`, and `vsrid_n_*`.
- Crypto extension intrinsics: SM3/SM4 (`vsm3partw1`, `vsm3partw2`, `vsm3ss1`, `vsm3tt*`, `vsm4ekey`, `vsm4e`), SHA3/SHA512 (`vrax1`, `vxarq_u64`, `vsha512h`, `vsha512h2`, `vsha512su0`, `vsha512su1`), CRC (`__crc32d`, `__crc32cd`), and JavaScript conversion (`__jcvt`).
- Vector permutation and table lookup families: `vtrn1`, `vtrn2`, `vzip1`, `vzip2`, `vuzp1`, `vuzp2`, `vtbl*`, `vtbx*`, `vqtbl*`, `vqtbx*`, and private LLVM-backed table lookup helpers.
- Fused multiply/add/subtract and widening multiply families: `vfma*`, `vfms*`, `vmls*`, `vmul*`, `vmull_high*`, `vmlal_high*`, `vmlsl_high*`, `vfmlal*`, and `vfmlsl*`.
- Comparison and conversion families: `vceqz*`, `vcge*`, `vcgez*`, `vcgtz*`, `vclt*`, `vcle*`, `vcled*`, `vtst*`, `vcvt*`, `vcvta*`, and `vcvtm*`.
- Reductions and pairwise operations: `vpadd*`, `vaddv*`, `vaddlv*`, `vmaxv*`, `vminv*`, `vpmin*`, `vpmax*`, `vpminnm*`, `vpmaxnm*`, and `vpmaxnm`/`vpminnm` vector variants.
- Memory access definitions: several `vst1*`, `vld1*`, and `vld4*` tuple/replicate entries with unsafe pointer safety.
- Newer feature-gated operations near the end: `vamax`, `vamin` under `faminmax`, `vluti2*`/`vluti4*` under `lut`, and `vscale*` under `fp8`.

## APIs And Data Defined

- The generated API surface is Rust intrinsic functions whose names are produced from templated YAML names such as `vrecpe{type[0]}`, `vzip1{neon_type[0].no}`, or `vluti4q_laneq_{neon_type[0]}_x2`.
- Each entry binds one or more concrete Rust signatures through the `types` matrix. Type rows cover scalar primitives (`i8`, `u64`, `f32`, `f64`, `f16`), vector aliases (`int8x8_t`, `float64x2_t`, `poly16x8_t`), and tuple/vector aggregate aliases (`uint8x16x4_t`, `float16x8x2_t`, etc.).
- Attributes define public stability and codegen requirements. Stable NEON entries use anchors such as `*neon-stable` and `*neon-stable-fp16`; unstable entries use `unstable` feature names such as `stdarch_neon_sm4`, `stdarch_neon_ftts`, `faminmax`, `neon-unstable-feat-lut`, and `neon-unstable-fp8`.
- Many APIs expose const-generic immediates through `static_defs`, typically `const N: i32`, `const LANE: i32`, `const INDEX: i32`, `const LANE1: i32, const LANE2: i32`, `const IMM2: i32`, `const IMM5: i32`, or `const IMM6: i32`.
- Const-generic argument order is preserved by `rustc_legacy_const_generics`, so call syntax compatibility depends on the numeric indexes in these attributes matching the generated function argument positions.
- Safety is mostly `safe`, but pointer-based load/store and feature-dependent lookup table entries use explicit unsafe safety metadata such as `safety: unsafe: [neon]`.
- Several entries are `visibility: private` helper intrinsics for table lookup (`vqtbl*`, `vqtbx*`) that expose direct LLVM links but are intended as implementation details for public wrappers.
- `big_endian_inverse: true` marks entries whose lane/order semantics require generator handling for big-endian targets, especially permutation, table, pairwise, crypto, and some scalar lane helper functions.

## Control Flow

The file itself contains no runtime branches, but its `compose` forms describe generated Rust implementation flow:

1. Input values and const-generic immediates enter a generated Rust intrinsic.
2. Immediate constraints are checked with `static_assert!` or `static_assert_uimm_bits!`.
3. The function either calls a linked LLVM intrinsic, calls another generated NEON intrinsic, performs a portable SIMD operation, builds a temporary vector/tuple, or reinterprets data with `transmute`.
4. For scalar wrappers, the common pattern is duplicate scalar inputs into a vector, call the vector intrinsic, and extract lane zero with `vget_lane_*`.
5. For lane variants, the common pattern is validate `LANE`, extract a lane from a scalar or vector operand, duplicate it to the target shape with `vdup*`, and call the vector form.
6. For high-half/narrow/widening forms, the common pattern is call a low/base intrinsic on extracted high lanes or duplicate scalar lane operands, then combine with an existing low vector via `vcombine*`.
7. For table and extended table lookup, public wrappers often assemble wider table tuples from smaller pieces, zero-fill missing table slots, compare indices against table bounds, then select either the lookup result or the original accumulator.

Representative direct LLVM lowering appears in reciprocal estimates/steps (`llvm.aarch64.neon.frecpe.*`, `frecps.*`, `frsqrte.*`, `frsqrts.*`), saturating arithmetic (`suqadd`, `usqadd`, `sqabs`, `sqshlu`), crypto (`llvm.aarch64.crypto.*`), table lookup (`llvm.aarch64.neon.tbl*`, `tbx*`), memory (`ld4r`, `st1x*`), conversions (`fcvt*`, `llvm.fptosi.sat.*`, `llvm.fptoui.sat.*`), and new extension intrinsics (`famax`, `famin`, `vluti*`, `fp8.fscale`).

## State And Data Effects

- Most generated functions are pure value transformations with no mutable state in the YAML. They operate on scalar/vector arguments and return computed scalar/vector values.
- Pointer-based `vld1*`, `vld4*`, and `vst1*` entries perform memory reads or writes in generated code. Their unsafe safety classification reflects pointer validity, alignment/size expectations, and target-feature requirements.
- Const-generic immediates are compile-time state that control lane selection, shift amounts, table indices, and crypto rotate/immediate forms. Invalid values should fail at compile time via static assertions.
- Floating-point entries depend on architecture rounding and instruction semantics, including current rounding mode for some `frint*`/round-to-integer entries and precise fused multiply-add/subtract behavior for `vfma*`/`vfms*`.
- Table lookup and extended table lookup entries preserve or zero data according to index bounds. `vtbx*` wrappers explicitly use masks and `simd_select` to keep accumulator lanes when indices are out of range.
- Reinterpret entries deliberately preserve bit patterns while changing Rust vector types. Their safety is marked safe because the generator is expected to emit well-sized vector type transmutations only.

## Dependencies

- The spec depends on YAML anchors defined earlier in the file, including stability, target-feature, endian, and architecture gates such as `*neon-stable`, `*neon-fp16`, `*neon-stable-fp16`, `*neon-unstable-f16`, `*target-not-arm64ec`, `*cfg-little-endian`, `*cfg-big-endian`, `*enable-fhm`, and extension-specific unstable anchors.
- Generated code depends on helper macros and functions from the stdarch generation/runtime environment: `static_assert!`, `static_assert_uimm_bits!`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `transmute`, `simd_select`, `simd_eq`, `simd_ge`, `simd_gt`, `simd_lt`, `simd_le`, `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_cast`, `simd_reduce_*`, and `vdup*`/`vget*`/`vcombine*` helpers.
- Many compose recipes call intrinsics defined outside this chunk or earlier within the same file, for example `vqshrun_n_*`, `vsqadd_*`, `vfma_*`, `vfms_*`, `vabd_*`, `vabal_*`, `vmlal_high_*`, `vmlsl_high_*`, `vmull_high_*`, `vqtbl*`, `vqtbx*`, and numerous lane duplicate/extract functions.
- Direct codegen depends on LLVM AArch64 intrinsic names and signatures. The YAML `LLVMLink` entries include arch selectors such as `aarch64,arm64ec`, but several fp16 and feature-specific entries are separately guarded away from ARM64EC.
- Feature-gated entries depend on target features including `neon`, `fp16`, `fhm`, `sm4`, `sha3`, `frintts`, `crc`, `aes`, `faminmax`, `lut`, `fp8`, and `jsconv`.
- Tuple load/store and table lookup entries depend on vector tuple layout conventions such as fields `a.0`, `a.1`, `a.2`, and `a.3` matching the generated tuple structs.

## Risks And Invariants

- Immediate validation is a central invariant. Wrong `static_assert` bounds or `static_assert_uimm_bits!` widths can generate functions that accept invalid lanes, shifts, table indices, or crypto immediates, producing LLVM verifier failures or wrong instructions.
- `rustc_legacy_const_generics` indexes must match argument order. A mismatch changes public call syntax or breaks compatibility for existing users of these intrinsics.
- Direct LLVM intrinsic signatures must match generated arguments and return types exactly. Several `LLVMLink` blocks override `arguments` or `return_type`; mistakes here are likely to surface as generator/codegen failures rather than ordinary Rust type errors.
- Endianness is a recurring hazard. Entries with `big_endian_inverse: true` and separate little/big-endian definitions must preserve architectural lane semantics on both endian modes.
- ARM64EC exclusions must remain aligned with LLVM/backend support. Many fp16/fhm entries include `*target-not-arm64ec`, while other LLVM links include `arm64ec`; inconsistent gating could expose unsupported intrinsics on one target.
- Safe wrappers that use `transmute` rely on exact size/layout equivalence between vector aliases. Adding a type row with a mismatched vector size would turn a declarative safe intrinsic into generated unsound or uncompilable Rust.
- Wrapper entries often recursively call similarly named generated functions. Name-template errors can accidentally call the wrapper itself or a wrong signedness/width variant.
- Table lookup wrappers are especially sensitive to signed versus unsigned index reinterpretation, zero-filled table extension, and out-of-range selection behavior. A wrong threshold such as 8, 16, 24, or 32 changes architectural `tbl`/`tbx` semantics.
- Pointer load/store entries are unsafe but still require correct pointer type lowering. Casting `a as _` and transmuting pointer element types must preserve LLVM intrinsic expectations.
- Several scalar floating-point f16 entries are unstable while vector fp16 variants are stable under different anchors. Stability and target-feature gates must not accidentally broaden or narrow the public API.
- The chunk begins in the middle of a previous top-level entry. Any analysis of the first visible `static_defs`/`types` block must account for the missing `name`, `doc`, and beginning of that entry in the preceding chunk.

## Unresolved Cross-Chunk References

- The first visible lines are the continuation of an entry that began before line 8134, likely a high-half saturating shift/narrow compose block. Its function name, documentation, and full type context are outside this chunk.
- YAML anchors and aliases referenced throughout this range are defined earlier in the file, so their complete expansion is not visible here.
- Many helper intrinsics called by `compose` are defined earlier in `aarch64.spec.yml` or in neighboring shared NEON spec files. This chunk cannot independently prove that every referenced `vdup*`, `vget*`, `vcombine*`, `vfma*`, `vfms*`, `vabd*`, or conversion helper exists with the expected signature.
- Generator semantics for `FnCall`, `LLVMLink`, `Identifier`, `Let`, `UnsafeSymbol`, `Symbol`, `assert_instr`, `big_endian_inverse`, and `safety` are outside this YAML chunk.
- The mapping from generated YAML entries to final Rust modules, tests, target attributes, and documentation is controlled by `stdarch-gen-arm` code outside this source slice.
- LLVM support for newer feature intrinsics (`faminmax`, `lut`, `fp8`, `jsconv`, SM3/SM4/SHA3/SHA512) must be verified against backend definitions outside this spec.


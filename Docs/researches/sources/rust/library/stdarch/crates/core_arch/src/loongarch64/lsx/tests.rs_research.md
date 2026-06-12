# Research: sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/tests.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c7f9c0e99190_0001: lines 1-8959
- chunk_a5b7b9f191c8_0002: lines 8960-9562

## Synthesized Findings

### chunk_c7f9c0e99190_0001 lines 1-8959

# Chunk Research: chunk_c7f9c0e99190_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/tests.rs`  
Line range: 1-8959

## Scope Summary

This chunk is the first and largest portion of an automatically generated Rust test source for LoongArch LSX intrinsics. The header states that the file is generated and points maintainers to `crates/stdarch-gen-loongarch/README.md`. The visible range imports LoongArch64 intrinsic APIs and portable SIMD vector constructors from `crate::core_arch::{loongarch64::*, simd::*}`, imports `crate::mem::transmute`, uses `std::hint::black_box`, and uses the `stdarch_test::simd_test` procedural test attribute.

The chunk contains 678 `unsafe fn test_lsx_*` test entries by function start. All are annotated with `#[simd_test(enable = "lsx")]`, so each test is gated to run with LSX enabled. Most tests are fully visible and follow a generated one-intrinsic-per-test pattern. The chunk ends inside `test_lsx_vfcmp_cle_s`, after the visible `transmute(lsx_vfcmp_cle_s(` call and before the full call arguments and assertion close are visible.

## APIs And Test Surface

The visible test functions exercise LSX intrinsics whose Rust symbols use the `lsx_*` naming convention. These are not public APIs exported by this file; they are generated test entry points that validate public/unstable core architecture intrinsics.

Major covered intrinsic families include:

- Shift, rotate, and rounding shift families: `vsll`, `vslli`, `vsra`, `vsrai`, `vsrar`, `vsrari`, `vsrl`, `vsrli`, `vsrlr`, `vsrlri`, `vrotr`, `vrotri`, and many narrowing/rounding/saturating forms such as `vsrlni`, `vsrlrni`, `vsrani`, `vsrarni`, `vssrlni`, `vssrlrni`, `vssrani`, and `vssrarni`.
- Bit operations: `vbitclr`, `vbitclri`, `vbitset`, `vbitseti`, `vbitrev`, `vbitrevi`, `vand_v`, `vandi_b`, `vor_v`, `vori_b`, `vnor_v`, `vnori_b`, `vxor_v`, `vxori_b`, `vandn_v`, `vorn_v`, `vbitsel_v`, `vbitseli_b`, `vpcnt`, `vclo`, and `vclz`.
- Integer arithmetic and comparisons: `vadd`, `vaddi`, `vsub`, `vsubi`, signed/unsigned `vmax`/`vmin`, immediate compare variants, `vseq`, `vslt`, `vsle`, `vsat`, `vadda`, saturating add/sub, average/rounded average, absolute difference, multiply/add/subtract, division, modulo, high multiply, widening add/sub/mul, and quadword add/sub/mul variants.
- Vector permutation and lane movement: `vreplve`, `vreplvei`, `vreplgr2vr`, `vpickev`, `vpickod`, `vilvh`, `vilvl`, `vpackev`, `vpackod`, `vshuf_h`, `vshuf_w`, `vshuf_d`, `vshuf4i_b/h/w/d`, `vpermi_w`, and the start of byte shuffle coverage later in the file.
- Scalar/vector extraction and insertion: `vpickve2gr_*`, unsigned extraction variants, `vinsgr2vr_*`, `vextrins_*`, and mask-producing tests such as `vmskltz_*`, `vmskgez_b`, and `vmsknz_b`.
- Floating-point operations and conversions: `vfadd`, `vfsub`, `vfmul`, `vfdiv`, `vfmadd`, `vfmsub`, `vfnmadd`, `vfnmsub`, min/max including absolute forms, classification, sqrt/reciprocal/estimate/rsqrt/logb/frint variants, half/single/double conversions, integer conversion/rounding families, and the first floating compare functions `vfcmp_caf_*`, `vfcmp_ceq_*`, `vfcmp_cle_d`, and partial `vfcmp_cle_s`.
- Memory and branch-like predicates: `vld`, `vst`, `vldx`, `vstx`, `vldrepl_*`, `vstelm_*`, `bnz_*`, and `bz_*`.

Immediate-operand intrinsics are called through const generics, for example `lsx_vslli_h::<6>`, `lsx_vbitseti_d::<27>`, `lsx_vshuf4i_d::<153>`, `lsx_vbsrl_v::<7>`, `lsx_vextrins_w::<57>`, `lsx_vldi::<3692>`, and many signed immediate cases such as `lsx_vmaxi_b::<-2>` and `lsx_vmini_b::<-14>`.

## Control Flow

Each visible test has straight-line control flow:

1. Construct one or more fixed input vectors or memory arrays with deterministic literal values.
2. Construct an expected result, usually as `i64x2` so the whole 128-bit vector can be compared by bit pattern.
3. Call one LSX intrinsic under `black_box` inputs to discourage constant folding or over-optimization.
4. Convert input vectors and returned intrinsic vectors with `transmute` so different vector element types can be interpreted as the intrinsic argument/result ABI types.
5. Compare the expected and actual value with `assert_eq!`.

There are no loops, helper functions, branches, trait implementations, modules, or local macros in this chunk. Test harness control is delegated entirely to `#[simd_test(enable = "lsx")]`.

Memory tests have a slightly different straight-line pattern. `vld` and `vldx` read from fixed stack arrays through raw pointers. `vst`, `vstx`, and `vstelm_*` mutate stack arrays through `as_mut_ptr()` and then compare the mutated array as a 128-bit bit pattern via `transmute`.

Predicate tests such as `lsx_bnz_*` and `lsx_bz_*` compare the intrinsic return to an `i32` value rather than `i64x2`.

## State And Data

The chunk has no global mutable state and no persistent local state across tests. All values are per-test stack locals:

- SIMD vector inputs such as `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u8x16`, `u16x8`, `u32x4`, and `u64x2`.
- Floating-point test bit patterns represented as unsigned integer vectors (`u32x4` for single precision and `u64x2` for double precision), preserving exact IEEE encodings while avoiding decimal float formatting ambiguity.
- Expected outputs mostly represented as `i64x2`, even when the semantic lane type differs, to validate raw vector bits.
- Temporary mutable output arrays in store and store-element tests.

The only mutation visible is confined to local stack arrays passed to store intrinsics. There is no shared state, no allocation, and no I/O.

## Dependencies

The chunk depends on:

- `crate::core_arch::loongarch64::*` for the LSX intrinsic functions under test.
- `crate::core_arch::simd::*` for fixed-size SIMD vector constructors and vector types.
- `crate::mem::transmute` for unchecked bit reinterpretation between SIMD types, arrays, and scalar results.
- `std::hint::black_box` to keep intrinsic calls from being trivially folded away by the optimizer.
- `stdarch_test::simd_test`, which provides the target-feature-aware test harness and enables the `"lsx"` feature for each test.
- The generated source contract described by `crates/stdarch-gen-loongarch/README.md`, because edits should be made in the generator rather than this file.

## Risks And Maintenance Notes

- The file is generated; hand edits in this chunk are likely to be overwritten and may diverge from the generator.
- Every test function is `unsafe` because it directly exercises architecture intrinsics, raw pointers, and `transmute`. Type/size mismatches in vector or array transmutation would be undefined behavior or compile-time failures depending on the mismatch.
- Expected values are opaque literal bit patterns. They provide strong regression checks for exact lowering but make semantic review difficult without consulting the generator or the LoongArch LSX ISA reference.
- Const-generic immediates must remain in the valid range required by each intrinsic. The test source relies on compile-time checking of these immediate arguments.
- Store/load tests pass raw pointers to stack arrays. The visible offsets are zero in this chunk, but the correctness still depends on intrinsic alignment/offset semantics and the stack arrays being large enough for the accessed width.
- Floating-point tests compare exact bit patterns. This is appropriate for intrinsic lowering tests, but it is sensitive to target semantics for NaNs, rounding modes, signed zeros, and fused operations.
- The `black_box(transmute(...))` pattern is intentionally repetitive. Refactoring it into helpers could change optimization behavior or obscure generated one-to-one intrinsic coverage.

## Unresolved Cross-Chunk References

- The chunk ends at line 8959 inside `test_lsx_vfcmp_cle_s`; the remainder of that intrinsic call, assertion, and function body is in the next chunk.
- Additional floating compare families after `vfcmp_cle_s` are visible only by looking beyond this chunk, so whole-file coverage for `vfcmp_*` cannot be confirmed from this chunk alone.
- The generator README and the intrinsic definitions in `core_arch::loongarch64` are referenced but not part of this chunk, so the source of literal test vectors and the exact intrinsic contracts remain external.
- Because this is an oversized-file chunk report, final conclusions about full-file ordering, complete generated coverage, and merged per-file research should be made only after later chunks are reconciled.


### chunk_a5b7b9f191c8_0002 lines 8960-9562

# Chunk Research: chunk_a5b7b9f191c8_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/loongarch64/lsx/tests.rs`
Line range: 8960-9562

## Scope

This chunk is part of an automatically generated LoongArch LSX intrinsic test file. The visible range begins inside the tail of a previous `assert_eq!` block at lines 8960-8964, then defines standalone `#[simd_test(enable = "lsx")]` unsafe test functions for floating-point compare intrinsics and immediate vector replication intrinsics through line 9562.

## APIs Covered

The chunk exercises these LSX APIs from `core_arch::loongarch64::*`:

- Floating compare, compare-less-than: `lsx_vfcmp_clt_d`, `lsx_vfcmp_clt_s`.
- Floating compare, compare-not-equal: `lsx_vfcmp_cne_d`, `lsx_vfcmp_cne_s`.
- Floating compare, compare-ordered: `lsx_vfcmp_cor_d`, `lsx_vfcmp_cor_s`.
- Floating compare, compare-unordered/equal and unordered/relational forms: `lsx_vfcmp_cueq_d`, `lsx_vfcmp_cueq_s`, `lsx_vfcmp_cule_d`, `lsx_vfcmp_cule_s`, `lsx_vfcmp_cult_d`, `lsx_vfcmp_cult_s`, `lsx_vfcmp_cun_d`, `lsx_vfcmp_cun_s`, `lsx_vfcmp_cune_d`, `lsx_vfcmp_cune_s`.
- Floating compare, signaling/quiet predicate variants: `lsx_vfcmp_saf_d`, `lsx_vfcmp_saf_s`, `lsx_vfcmp_seq_d`, `lsx_vfcmp_seq_s`, `lsx_vfcmp_sle_d`, `lsx_vfcmp_sle_s`, `lsx_vfcmp_slt_d`, `lsx_vfcmp_slt_s`, `lsx_vfcmp_sne_d`, `lsx_vfcmp_sne_s`, `lsx_vfcmp_sor_d`, `lsx_vfcmp_sor_s`, `lsx_vfcmp_sueq_d`, `lsx_vfcmp_sueq_s`, `lsx_vfcmp_sule_d`, `lsx_vfcmp_sule_s`, `lsx_vfcmp_sult_d`, `lsx_vfcmp_sult_s`, `lsx_vfcmp_sun_d`, `lsx_vfcmp_sun_s`, `lsx_vfcmp_sune_d`, `lsx_vfcmp_sune_s`.
- Immediate vector replication: `lsx_vrepli_b::<-452>`, `lsx_vrepli_d::<-330>`, `lsx_vrepli_h::<139>`, `lsx_vrepli_w::<-110>`.

The test functions themselves are private Rust test entry points named `test_lsx_*`. They are exposed to the test harness through `#[simd_test(enable = "lsx")]`, which gates execution on LSX availability.

## Control Flow

Each visible complete test follows the same straight-line pattern:

1. Construct one or two input vectors using `u64x2::new` for `_d` double-width compare tests or `u32x4::new` for `_s` single-width compare tests.
2. Construct the expected result with `i64x2::new`.
3. Call the target LSX intrinsic inside `assert_eq!`.
4. Convert integer bit-pattern vectors to the intrinsic argument/result vector types with `transmute`.
5. Wrap input operands in `black_box` so the compiler cannot trivially fold the intrinsic call away during testing.

The `vrepli_*` tests are even smaller: they construct only the expected `i64x2` result and assert that a const-generic immediate intrinsic produces the same 128-bit vector after `transmute`.

There are no branches, loops, helper calls defined in this chunk, or data-dependent control-flow decisions. Failure control flow is entirely `assert_eq!` panic behavior from the Rust test harness.

## State And Data

All state is local to each test function. The tests do not mutate globals or share values across functions.

The `_d` compare tests use two 64-bit integer lanes as raw IEEE-754 double bit patterns and expect a two-lane `i64x2` mask. The `_s` compare tests use four 32-bit integer lanes as raw IEEE-754 single bit patterns but still compare against an `i64x2`; each 64-bit expected element packs two 32-bit lane masks. Values such as `-1`, `0`, `4294967295`, and `-4294967296` encode all-ones/all-zero 32-bit lane masks in low or high halves of each 64-bit result lane.

The `vrepli_*` tests validate sign-extended or element-width-repeated immediates by checking the fully packed 128-bit result as two `i64` lanes. For example, the byte, halfword, word, and doubleword replication tests each choose one const immediate and compare the resulting replicated vector layout.

## Dependencies

Visible dependencies are inherited from the file prelude:

- `crate::core_arch::loongarch64::*` provides the LSX intrinsic functions.
- `crate::core_arch::simd::*` provides vector constructors such as `u64x2::new`, `u32x4::new`, and `i64x2::new`.
- `crate::mem::transmute` is used for bit-level vector reinterpretation.
- `std::hint::black_box` inhibits compile-time elision/folding of test operands.
- `stdarch_test::simd_test` supplies the LSX-enabled test attribute.

The chunk also depends on Rust's `assert_eq!` macro and on the target/runtime supporting LoongArch LSX for these tests to execute.

## Risks

- The tests rely heavily on `unsafe` `transmute`; correctness assumes the vector wrapper types have the expected 128-bit layouts and lane packing on LoongArch.
- The `_s` expected values are less readable because four 32-bit comparison masks are packed into two `i64` values; sign and half-lane packing mistakes can look like unusual decimal constants.
- Each intrinsic is tested with a single generated input pair, so coverage is smoke-test style rather than exhaustive. NaN, signed-zero, infinity, and exception-flag edge behavior is not visibly covered in this chunk, even though several predicate names distinguish ordered/unordered and signaling/quiet semantics.
- The immediate replication tests cover only one immediate per element size. They validate encoding and sign/replication behavior for those constants but not full immediate boundary coverage.
- The file is generated, so manual edits to the source test file would likely be overwritten by the generator referenced at the file top.

## Unresolved Cross-Chunk References

- Lines 8960-8964 are the closing portion of a test that began before this chunk. The intrinsic name, inputs, and expected result for that preceding test are outside the requested range.
- The import prelude and generator comment are outside this chunk; dependency names are inferred from the file-level context visible at the top of `tests.rs`.
- The actual intrinsic implementations, macro expansion of `#[simd_test]`, vector type definitions, and generator logic are outside this file chunk.
- The next chunk likely continues with additional LSX generated tests after `test_lsx_vrepli_w`; no downstream grouping or final per-file synthesis is performed here.


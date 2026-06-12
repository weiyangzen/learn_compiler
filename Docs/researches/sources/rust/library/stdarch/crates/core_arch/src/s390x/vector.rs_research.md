# Research: sources/rust/library/stdarch/crates/core_arch/src/s390x/vector.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8c9f71480fff_0001: lines 1-6679
- chunk_bd773f25c43b_0002: lines 6680-7616

## Synthesized Findings

### chunk_8c9f71480fff_0001 lines 1-6679

# Chunk Research: chunk_8c9f71480fff_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/s390x/vector.rs`
Line range: 1-6679

## Scope

This chunk covers the beginning of the s390x vector intrinsic module through the public wrapper layer and the beginning of its test module. The line range ends in the middle of `tests::test_vec_find_any_eq_or_0_idx_cc`, so later tests and any remaining declarations after line 6679 are intentionally treated as cross-chunk references.

## APIs And Types

The module defines unstable `stdarch_s390x` 128-bit vector types through `types!`: signed, unsigned, and boolean mask vectors for 8/16/32/64-bit integer lanes, plus `vector_float` and `vector_double`. It also implements conversions between Rust SIMD mask types and the s390x boolean mask vectors for 8/16/32-bit lanes.

The main exported API surface is a large set of `pub unsafe fn vec_*` wrappers. These expose C-style overloaded s390x builtins through Rust generics constrained by private traits in the internal `sealed` module. Covered families include arithmetic (`vec_neg`, `vec_add`, `vec_sub`, `vec_mul`, `vec_abs`, `vec_avg`, `vec_madd`, `vec_msub`), bit counting, min/max, rounding, logical operations, shifts/rotates, splat/generate-mask operations, permute/merge/reverse/pack/unpack operations, 128-bit add/sub/carry operations, Galois-field multiply-sum helpers, gather/scatter/select, floating-point data-class tests, string/find/compare-range operations, comparison predicates and reductions, extraction/insertion/promote, integer-float conversion helpers, copy-until-zero, and z16 NNP assist float16 conversion helpers.

The internal `sealed` module defines the overload contracts. Each trait, such as `VectorAdd`, `VectorLoad`, `VectorCompareRange`, or `VectorEqualityIdx`, maps a public generic wrapper to concrete implementations for supported vector types. The traits are intentionally private to the module, which prevents downstream crates from adding unsupported overloads.

The chunk declares an `unsafe extern "unadjusted"` block containing LLVM s390 and portable LLVM intrinsic bindings. These include vector shifts, permutes, sums, carry/borrow, find-any, length load/store, pack saturated, average, multiply-add, Galois-field, string search/compare, equality-index, nnp-assist, and portable floating min/max/rounding intrinsics.

Public constants `__VEC_CLASS_FP_*` provide the bit masks used by `vec_fp_test_data_class` and the convenience predicates `vec_all_nan`, `vec_all_numeric`, `vec_any_nan`, and `vec_any_numeric`.

## Control Flow

Most public functions are thin, inline, target-feature-gated dispatchers:

1. The public `vec_*` function receives typed vectors, immediates, or pointers.
2. Generic bounds select a private sealed trait implementation.
3. The implementation either calls an LLVM intrinsic binding, a Rust SIMD intrinsic from `crate::intrinsics::simd`, or a small local composition of shuffles, casts, reductions, bit operations, and `transmute`.
4. For condition-code intrinsics returning `PackedTuple<T, i32>`, implementations unpack the tuple and either return `(result, cc)` or write the condition code through a caller-supplied `*mut i32`.

The only substantial branching in this chunk is validation and const-time normalization. `validate_block_boundary` asserts that `vec_load_bndry` block sizes are powers of two from 64 through 4096. `genmasks` normalizes bit positions modulo lane width and treats `L > H` as a range ending at the lane maximum. `vec_msum_u128` validates that `D` is one of `0`, `4`, `8`, or `12`. Several immediate-based functions use `static_assert_uimm_bits!`.

Shift and rotate implementations explicitly reduce counts modulo lane width before using Rust SIMD shift/funnel operations, avoiding undefined behavior from oversized shift counts. Dynamic extract/insert helpers also modulo the lane index before calling `simd_extract_dyn` or `simd_insert_dyn`.

The test module begins at line 6050. It defines helper macros (`test_vec_1`, `test_vec_2`, and family-specific wrappers) and covers masks, arithmetic, absolute value, logical operations, rounding, whole-vector shifts, reverse/merge/permute, sqrt, and find-any/equality-index condition-code cases until the chunk ends mid-test.

## State And Data Representation

The module is essentially stateless. Persistent state is limited to type-level constants, const generic parameters, and compile-time masks. Runtime state is passed entirely through function arguments, return values, raw pointers, or condition-code output pointers.

Data is frequently represented as the same 128 bits under different lane types. `transmute` is used throughout to reinterpret between signed, unsigned, boolean, float, and raw integer representations. `PackedTuple<T, U>` is `repr(C, packed)` and models LLVM intrinsic returns that pair a vector result with a condition code.

`ShuffleMask<N>` and `ReverseMask<N>` build const SIMD shuffle masks for reverse, merge-high/low, even/odd lane selection, pack, and unpack. `genmask` and `genmasks` build byte and lane masks at compile time.

Pointer-facing APIs include unaligned load/store (`vec_xl`, `vec_xst`), length-limited load/store (`vec_load_len`, `vec_store_len`, packed-decimal rightmost load/store), block-boundary load (`vec_load_bndry` returning `MaybeUninit<T>`), gather/scatter element helpers, insert-and-zero, promote, and condition-code writes. These functions rely on caller-provided pointer validity.

## Dependencies

Internal dependencies:

- `crate::core_arch::simd::*` supplies Rust SIMD vector aliases and constructors used by tests and implementation helpers.
- `crate::intrinsics::simd::*` supplies operations such as `simd_add`, `simd_sub`, `simd_mul`, comparisons, reductions, casts, shuffles, FMA, bit operations, and dynamic extract/insert.
- `core::mem::transmute` and `MaybeUninit` are central to representation conversion and partial-vector semantics.
- `super::macros::*` supplies `types!`, `impl_vec_trait!`, `test_impl!`, and type-family macros such as `s_t_l!`, `t_u!`, `t_b!`, `l_t_t!`, `t_t_l!`, and `t_t_s!`.
- `stdarch_test::{assert_instr, simd_test}` is used only under tests for instruction selection checks and target-feature-enabled tests.

External compiler/architecture dependencies:

- LLVM s390 intrinsics via `#[link_name = "llvm.s390.*"]`.
- Portable LLVM numeric intrinsics such as `llvm.nearbyint`, `llvm.roundeven`, `llvm.minnum`, and `llvm.maxnum`.
- s390 target features: mostly `vector`, with selected APIs requiring `vector-enhancements-1`, `vector-enhancements-2`, `vector-packed-decimal`, or `nnp-assist`.

## Risks And Edge Cases

All public APIs in this chunk are `unsafe` and target-feature-gated. Callers must ensure the required CPU feature is available, raw pointers are valid for the load/store width or scalar element access, and condition-code output pointers are writable.

The implementation relies heavily on bit reinterpretation through `transmute`. This is appropriate for vector intrinsic bindings but makes type/layout assumptions critical. The `types!` macro and Rust SIMD ABI must preserve the expected 128-bit layout.

Several comments document known semantic or backend risks:

- Floating `vec_min`/`vec_max` use portable LLVM `minnum`/`maxnum` because the desired s390 intrinsics require `vector-enhancements-1`; the comments note the portable intrinsics have different semantics and reference an existing stdarch issue.
- Some comparison reductions are noted as non-optimal because of LLVM backend issues, but they are used to keep float comparisons available with only `vector`.
- `vec_srdb` uses `llvm.s390.vsrd` instead of an `llvm.fshr.i128` lowering path because the backend currently rewrites `fshr` to `fshl` in a problematic way.
- `vec_floate` cannot use the same poison shuffle mask as the C version, so it duplicates lanes after conversion.
- `VectorSigned` and `VectorUnsigned` note strong safety assumptions around float-to-integer SIMD casts; later tests outside this chunk also appear to discuss UB for negative float-to-unsigned conversions.
- `vec_test_mask` has an implementation comment saying its exact semantics are not well documented.
- `VectorPromote` zeroes a `MaybeUninit` vector before insertion because Rust does not support `MaybeUninit` SIMD element poison values, introducing an extra instruction compared with the C/LLVM model.

The `VectorPacks`, `VectorPacksu`, `VectorPacksCC`, `VectorPacksuCC`, `VectorMadd`, and related traits are annotated with `#[unstable(feature = "stdarch_powerpc", issue = "111145")]` inside this s390x module. This may be intentional reuse or a copy/paste inconsistency; it is visible in this chunk and should be checked during merged review.

The `validate_compare_range_imm` function is referenced through `const { validate_compare_range_imm };` in `VectorCompareRange` methods, but the visible code does not call it with `IMM`. This looks suspicious because it may not actually validate the const generic value; cross-checking compile behavior or later patches is recommended.

## Test Coverage Visible In This Chunk

Visible tests cover compile-time shuffle masks, generated masks, arithmetic wrapping behavior for sub/mul, abs/nabs, bitwise operations, floating round/floor/ceil/rint behavior including ties-to-even, whole-vector shifts, reverse bytes/elements, merge high/low, permute across multiple lane types including boolean masks, sqrt, and find-any equal/not-equal/index/condition-code cases.

The chunk stops before completing the find-any-or-zero condition-code test and before any later test cases. It therefore cannot confirm coverage for APIs declared earlier but tested after line 6679, such as 128-bit carry helpers, Galois-field operations, floating conversions, copy-until-zero, compare-range, extraction/insertion, nnp-assist helpers, and any final test module closure.

## Unresolved Cross-Chunk References

- Lines 6679 onward continue the `tests` module; this chunk ends before the current test function finishes.
- The rest of `vector.rs` after line 6679 may contain additional tests or helper declarations not covered here.
- `super::macros::*` is essential for macro expansion and overload matrices; only its visible use sites were considered here, not a full separate-file research pass.
- The final merged per-file report should reconcile the complete public API list with the remaining tail chunk, because this chunk likely declares most public APIs but not all test evidence.
- The final review should verify whether the `stdarch_powerpc` instability attributes on s390x traits and the apparent non-call to `validate_compare_range_imm(IMM)` are intentional.


### chunk_bd773f25c43b_0002 lines 6680-7616

# Chunk Research: chunk_bd773f25c43b_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/s390x/vector.rs`  
Line range: 6680-7616

## Scope

This chunk is the tail of the `#[cfg(test)]` test module for the s390x vector API. It starts inside `test_vec_find_any_eq_or_0_idx_cc`, then covers `test_vec_find_any_ne_or_0_idx_cc`, load/store boundary checks, and a large block of macro-generated and hand-written `#[simd_test]` cases. It ends with the closing brace of the test module.

The chunk does not define the public vector APIs; it validates APIs and sealed-trait implementations defined earlier in the same source file. Most tests require `#[simd_test(enable = "vector")]`, with narrower checks gated on `vector-enhancements-1` or `vector-enhancements-2`.

## APIs Exercised

- Find-any/equality index with condition code:
  - `vec_find_any_eq_or_0_idx_cc` is partially visible from the previous test and validates condition codes `2` and `3` plus index vector outputs.
  - `vec_find_any_ne_or_0_idx_cc` validates all four visible condition-code classes: zero found before match (`0`), not-equal match (`1`), both match and zero conditions (`2`), and no match/no zero (`3`).
- Memory and boundary APIs:
  - `vec_xl::<vector_unsigned_int>` loads a vector from a byte offset into a `u32` array, including an unaligned `2` byte offset.
  - `vec_xst` stores a vector at byte offsets `0` and `2`, validating byte-level placement across `u32` elements.
  - `__lcbb::<64>` returns byte counts to a 64-byte boundary, capped at 16 bytes.
- Packing, unpacking, average, rotate, arithmetic, and multiply helpers:
  - Macro tests cover `vec_pack`, `vec_packs`, `vec_packsu`, `vec_rl`, `vec_unpackh`, `vec_unpackl`, `vec_avg`, `vec_checksum`, `vec_add_u128`, `vec_mule`, `vec_mulo`, `vec_mulh`, and `vec_gfmsum`.
  - Hand-written tests cover `vec_addc_u128`, `vec_subc_u128`, `vec_gfmsum_128`, and `vec_msum_u128`.
- Selection, gather, floating-point class, and mask APIs:
  - `vec_sel` uses a boolean mask produced by `simd_eq`.
  - `vec_gather_element::<_, 0>` replaces one element of a vector from a pointer plus per-lane byte offsets.
  - `vec_fp_test_data_class`, `vec_all_nan`, `vec_any_nan`, `vec_all_numeric`, and `vec_any_numeric` validate NaN, zero, infinity, and normal classification behavior.
  - `vec_test_mask` validates condition-code-style integer results for bit-mask tests.
- String/search/copy APIs:
  - `vec_search_string_cc` and `vec_search_string_until_zero_cc` are gated on `vector-enhancements-2`; both inspect the result byte at lane `7` and the returned condition code.
  - `vec_cp_until_zero` and `vec_cp_until_zero_cc` copy vectors through the first zero element and optionally return a condition code.
- Conversion and extension APIs:
  - `vec_doublee`, `vec_floate`, `vec_extend_s64`, `vec_signed`, and `vec_unsigned` are tested for lane selection, NaN/infinity propagation, truncation toward zero, and sign extension from smaller signed vectors.
- Shift/compare/range APIs:
  - `vec_sld`, `vec_sldw`, `vec_sldb`, and `vec_srdb` validate byte/word/bit double-vector shifts with immediate constants.
  - Local constants `GT`, `LT`, and `EQ` encode compare-range predicates and feed `vec_cmprg`, `vec_cmpnrg`, `vec_cmprg_idx`, `vec_cmpnrg_idx`, `vec_cmprg_or_0_idx`, and `vec_cmpnrg_or_0_idx`.
  - Floating-point compare wrappers `vec_cmpgt`, `vec_cmpge`, `vec_cmplt`, `vec_cmple`, `vec_cmpeq`, and `vec_cmpne` are checked for expected NaN semantics.
  - Floating-point `vec_max` and `vec_min` are tested for NaN selection behavior on `f32x4` and `f64x2`.
- Multiply-add and element APIs:
  - `vec_meadd`, `vec_moadd`, `vec_mhadd`, and `vec_mladd` validate unsigned and signed multiply-add variants.
  - `vec_extract`, `vec_insert`, `vec_promote`, and `vec_insert_and_zero` validate indexed element access, insertion, and vector construction.

## Control Flow

The control flow is flat test execution. Each `#[simd_test]` function constructs vectors, calls one or more unsafe vector intrinsics/wrappers, then asserts exact vector lanes or returned integer condition codes.

The macro-generated cases flow through `test_vec_1!` and `test_vec_2!` defined earlier in the test module. Those macros convert portable SIMD test vectors into the s390x vector wrapper types, call the named unsafe API, convert the result back into a portable SIMD value, and assert equality. Because of this, many APIs in this chunk share a uniform testing pattern even though their implementations are unrelated.

The hand-written tests are used where the API has extra state, pointer input, returned tuples, immediate const parameters, or lane values that cannot be expressed cleanly through the two generic test macros. Examples include condition-code tuple returns, byte-offset loads/stores, pointer-based gather/insert-and-zero, and `MaybeUninit` from `vec_promote`.

## State and Data

- Test state is local to each test function. There is no persistent mutable module state.
- Vector state is represented by s390x vector wrapper constructors such as `vector_unsigned_int([...])`, `vector_signed_short([...])`, `vector_double([...])`, and portable SIMD constructors such as `u32x4::new` through test macros.
- Returned condition codes are stored in local integers or returned tuple elements; `vec_fp_test_data_class` mutates a local `cc` through a raw mutable pointer.
- Pointer-dependent tests use stack arrays or references:
  - `vec_xl` and `vec_xst` read/write stack arrays with byte offsets.
  - `__lcbb` uses a statically allocated `#[repr(align(64))]` array to make boundary expectations deterministic.
  - `vec_gather_element` reads from stack arrays via raw pointers.
  - `vec_insert_and_zero` reads a scalar through a raw pointer.
- `vec_promote` returns `MaybeUninit<vector_unsigned_int>` and the test immediately calls `assume_init()` after invoking the target API.

## Dependencies

- Depends on the surrounding test module imports and helper macros, especially `simd_test`, `test_vec_1!`, `test_vec_2!`, `s_t_l!`, vector constructors, `as_array`, and portable SIMD aliases such as `u32x4`, `f32x4`, and `f64x2`.
- Depends on earlier public wrappers and sealed traits in this file for every `vec_*` API invoked here.
- Depends on s390x target-feature availability:
  - Most tests require `vector`.
  - `test_vec_bperm_u128` and `test_vec_msum_u128` require `vector-enhancements-1`.
  - `test_vec_search_string_cc`, `test_vec_search_string_until_zero_cc`, `test_vec_sldb`, and `test_vec_srdb` require `vector-enhancements-2`.
- Depends on compiler intrinsics and SIMD operations used by earlier implementations, including `simd_eq`, casts/transmutes, instruction wrappers such as `vcksm`, `vgfmg`, `vbperm`, and vector string/range instructions.

## Risks and Edge Cases

- The chunk starts mid-test at line 6680, so the first visible assertions depend on setup and comments from the previous chunk. A merged report must not treat lines 6680-6692 as a standalone test definition.
- Several tests assert condition-code values (`0`, `1`, `2`, `3`) whose meanings are API-specific and hardware-instruction-specific. These are high-value regression tests but also brittle if wrapper semantics are intentionally adjusted.
- Byte-offset load/store tests intentionally use unaligned offsets. Their correctness depends on the implementation using byte addressing and unaligned vector reads/writes, not element-index addressing.
- `vec_floate` intentionally ignores lanes `1` and `3`; the test only validates lanes `0` and `2`, matching the local note that the Rust implementation initializes lanes that are poison in the C version.
- Floating-point comparison, min, max, and classification tests encode specific NaN behavior. These tests are sensitive to any change from IEEE/LLVM SIMD behavior to architecture-specific floating-point instruction behavior.
- `vec_unsigned` includes a note that converting negative floating-point values is UB and only tests non-negative inputs.
- Pointer-based tests are safe only because the arrays and references are local, aligned enough for the operation being modeled, and have sufficient length for the byte offsets used.
- Immediate-argument tests such as `vec_msum_u128::<0|4|8|12>`, `vec_sld::<_, 4>`, `vec_sldw::<_, 1>`, `vec_sldb::<_, 4>`, and `vec_srdb::<_, 4>` cover valid immediates but do not test compile-time rejection of invalid immediates.
- Some expected values for Galois-field operations, bit permutations, and multiply-high operations are opaque constants. They provide regression coverage but require cross-checking with earlier implementation chunks or ISA documentation to explain derivation.

## Unresolved Cross-Chunk References

- The definitions of the public wrappers and their sealed traits are outside this chunk. The merge should connect these tests to earlier implementation chunks for `VectorPack`, `VectorPacks`, `VectorPacksu`, `VectorMule`, `VectorMulo`, `VectorMulh`, `VectorGfmsum`, `VectorCompareRange`, `VectorComparePredicate`, `VectorEquality`, `VectorExtract`, `VectorInsert`, `VectorPromote`, and related traits.
- The first test fragment for `vec_find_any_eq_or_0_idx_cc` starts before line 6680; prior cases and the function header are in the previous chunk.
- The test macros `test_vec_1!` and `test_vec_2!` are defined earlier in the test module and are required to understand the many compact macro invocations in this chunk.
- The exact semantics of condition-code tuples returned by find-any, string search, copy-until-zero, range compare, and floating-point class APIs are implemented earlier and should be reconciled with the expected condition-code assertions here.
- The module closing brace at line 7616 implies this chunk completes the test module. Any merged per-file report should identify whether later chunks exist for post-test code; from this slice, no later code is visible.


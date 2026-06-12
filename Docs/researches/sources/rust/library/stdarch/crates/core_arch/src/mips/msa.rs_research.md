# Research: sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e0fbcc7d9bf4_0001: lines 1-6635
- chunk_9c734549d1b1_0002: lines 6636-15322
- chunk_32a406903d3a_0003: lines 15323-18403

## Synthesized Findings

### chunk_e0fbcc7d9bf4_0001 lines 1-6635

# Chunk Research: chunk_e0fbcc7d9bf4_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs`  
Line range: 1-6635

## Scope

This chunk is the opening half of the Rust `core_arch::mips::msa` intrinsic module for MIPS SIMD Architecture. It defines the MSA vector newtypes, imports `crate::mem` for bit reinterpretation, declares the raw LLVM MIPS MSA intrinsics in an `unsafe extern "C"` block, and exposes the first long sequence of stable-shaped but unstable Rust wrappers.

The range contains 10 public vector types, 527 raw `msa_*` extern declarations, and 364 complete public `__msa_*` wrapper functions. The complete wrapper sequence starts at `__msa_add_a_b` and ends at `__msa_min_s_w`; line 6635 begins the doc comment for the next wrapper, `__msa_min_s_d`, but the function body is outside this chunk.

## APIs And Entry Points

- Vector type API: `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v16u8`, `v8u16`, `v4u32`, `v2u64`, `v4f32`, and `v2f64`, all declared through the repository's `types!` macro and gated as `#[unstable(feature = "stdarch_mips", issue = "111198")]`.
- Raw backend API: an `#[allow(improper_ctypes)] unsafe extern "C"` block maps Rust declarations such as `msa_add_a_b`, `msa_fadd_w`, and `msa_maxi_u_d` to LLVM symbols like `llvm.mips.add.a.b`, `llvm.mips.fadd.w`, and `llvm.mips.maxi.u.d`.
- Public wrapper API: every complete wrapper is `pub unsafe fn`, `#[inline]`, `#[target_feature(enable = "msa")]`, and unstable under `stdarch_mips`. Test builds additionally use `#[cfg_attr(test, assert_instr(...))]` to assert the generated MSA instruction mnemonic.
- Complete integer and bit-manipulation families visible here include `add_a`, `adds_a`, `adds_s`, `adds_u`, `addv`, `addvi`, `and`, `andi`, `asub_s/u`, `ave_s/u`, `aver_s/u`, `bclr`, `bclri`, `binsl`, `binsli`, `binsr`, `binsri`, `bmnz`, `bmnzi`, `bmz`, `bmzi`, `bneg`, `bnegi`, `bnz`, `bsel`, `bseli`, `bset`, `bseti`, `bz`, `ceq`, `ceqi`, `cle_s/u`, `clei_s/u`, `clt_s/u`, and `clti_s/u`.
- Complete scalar/control and memory-like wrappers visible here include `__msa_cfcmsa`, `__msa_ctcmsa`, signed and unsigned `copy_*`, lane `insert_*`, `insve_*`, immediate loads `ldi_*`, and memory loads `ld_*`.
- Complete arithmetic, dot-product, and rearrangement families visible here include `div_s/u`, `dotp_s/u`, `dpadd_s/u`, `dpsub_s/u`, `hadd_s/u`, `hsub_s/u`, `ilvev`, `ilvl`, `ilvod`, `ilvr`, `madd_q`, `maddr_q`, `maddv`, `max_a/s/u`, `maxi_s/u`, `min_a`, and `min_s` through word lanes.
- Floating-point wrappers visible here cover `fadd`, floating compare predicates (`fcaf`, `fceq`, `fcle`, `fclt`, `fcne`, `fcor`, `fcueq`, `fcule`, `fcult`, `fcun`, `fcune`, plus signaling `fs*` variants), `fclass`, `fdiv`, `fexdo_w`, `fexp2`, `fexupl_d`, `fexupr_d`, integer/float conversions (`ffint`, `ffql`, `ffqr`, `ftint`, `ftq`, `ftrunc`), `fill`, `flog2`, `fmadd`, `fmsub`, `fmax`, `fmin`, `fmul`, `frint`, `frcp`, `frsqrt`, `fsqrt`, and `fsub`.

## Control Flow

There is almost no algorithmic branching in this chunk. The module is a large one-to-one wrapper layer:

1. Public callers enter an unsafe `__msa_*` function.
2. The wrapper relies on the caller satisfying `#[target_feature(enable = "msa")]` requirements.
3. Const-generic immediate wrappers validate compile-time immediates with `static_assert_uimm_bits!` or `static_assert_simm_bits!`.
4. The wrapper calls the corresponding raw `msa_*` extern, sometimes using `mem::transmute` to adapt signedness or vector element type without changing the 128-bit register bits.
5. The LLVM MIPS intrinsic lowers to the actual MSA instruction; in tests, `assert_instr` checks the expected instruction spelling.

The only conditional compilation in this range is the test-only import and instruction assertions. The 16-bit floating-point forms are intentionally commented out rather than conditionally compiled.

## State And Data Flow

- The module owns no runtime state. Data flows from vector inputs to LLVM intrinsic calls and back as vector or scalar results.
- All vector values are 128-bit lane aggregates. Many wrappers transmute the second operand before calling the extern, mostly to satisfy a raw intrinsic signature while preserving identical register bits across signed and unsigned lane views.
- Comparison wrappers return signed integer vector masks (`v16i8`, `v8i16`, `v4i32`, `v2i64`) even for unsigned comparisons, matching the MSA mask convention.
- Branch-test style wrappers (`__msa_bnz_*` and `__msa_bz_*`) reduce vector predicates to `i32` status results.
- Control-register wrappers expose scalar state: `__msa_cfcmsa` reads an MSA control register selected by a 5-bit unsigned immediate, and `__msa_ctcmsa` writes a scalar `i32` value to one.
- Copy wrappers extract one lane as signed or unsigned scalar values; insert and insve wrappers write scalar or vector-lane data back into an existing vector.
- Load wrappers accept raw `*mut u8` pointers and signed offset immediates. They return typed vector values but do not express alignment, provenance, or memory validity in the type system.
- Immediate wrappers use const generics plus `#[rustc_legacy_const_generics(...)]`, so the logical immediate argument remains source-compatible with older intrinsic call syntax while being statically checked.

## Dependencies

- `types!` must be available from the surrounding `core_arch` infrastructure and must define the SIMD vector ABI representation used by Rust and LLVM.
- `crate::mem` supplies `mem::transmute`; correctness depends on the source and target vector types having the same size and ABI-compatible layout.
- `static_assert_uimm_bits!` and `static_assert_simm_bits!` are required from shared stdarch macro infrastructure for compile-time immediate range checking.
- Rust compiler support is required for `#[target_feature(enable = "msa")]`, `#[rustc_legacy_const_generics]`, unstable `stdarch_mips`, and the MIPS MSA LLVM intrinsic symbols.
- Test-only dependency: `stdarch_test::assert_instr` verifies generated instruction names when building the module tests.
- The file cites the MIPS SIMD Architecture reference manual as the semantic authority for instruction behavior.

## Risks And Edge Cases

- All public wrappers are unsafe. Calling them on a target without MSA support, or from code that has not satisfied target-feature requirements, is undefined or target-invalid behavior.
- The extern block uses `#[allow(improper_ctypes)]` for SIMD vector arguments. ABI mismatches between Rust vector types and LLVM intrinsic expectations would affect every wrapper.
- Heavy use of `mem::transmute` is bit-preserving but fragile if vector type definitions ever change size, alignment, or representation.
- Immediate range checks are distributed manually across wrappers. A wrong bit width, signedness, or legacy const-generic position would compile the wrong public contract for an instruction.
- Raw pointer load wrappers do not encode memory validity, alignment, mutability semantics, or offset safety. The `*mut u8` parameter is used even for loads.
- Integer division and remainder-like families visible in this chunk delegate semantics entirely to MSA/LLVM; edge cases such as division by zero or signed overflow are not guarded in Rust.
- Floating-point compare and conversion wrappers inherit MSA behavior for NaNs, signaling predicates, rounding modes, and control-register effects. The Rust wrapper layer does not document or enforce those details.
- Three 16-bit floating-point extern declarations and wrappers are commented out with `FIXME: 16-bit floats`. This leaves visible gaps around `fexdo_h`, `fexupl_w`, and `fexupr_w`.
- The source range ends in the documentation for `__msa_min_s_d`; a chunk-local parser must not treat that function as complete in this chunk.

## Unresolved Cross-Chunk References

- The implementation of `__msa_min_s_d` begins after line 6635 and belongs to the next chunk.
- The raw extern block declares many intrinsics whose public wrappers are outside this chunk, starting after the `min_s` family and continuing through remaining min/mod/move/multiply/pack/saturate/shift/store/subtract/shuffle/xor APIs.
- The test module starts much later in the file, outside this chunk, so runtime examples and expected values for these wrappers are not visible here.
- Macro definitions for `types!`, `static_assert_uimm_bits!`, `static_assert_simm_bits!`, and `simd_test` are external to this file and need separate research for their exact compile-time behavior.
- The commented 16-bit float support references an unresolved `f16x8` type and missing LLVM bindings; whether later chunks or other modules provide that type is not established by this range.


### chunk_9c734549d1b1_0002 lines 6636-15322

# Chunk Research: chunk_9c734549d1b1_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs`
Line range: 6636-15322

## Scope

This chunk covers the latter part of the public MIPS MSA intrinsic wrapper table and the first large portion of the file-local test module.

The public wrapper portion begins mid-family at `__msa_min_s_d` and runs through `__msa_xori_b` before `#[cfg(test)] mod tests` starts at line 9184. The test portion starts from addition/absolute-add wrappers and reaches `test_msa_maxi_s_w`, ending inside a commented-out `test_msa_maxi_s_d` block. Both the opening public API sequence and trailing tests continue across chunk boundaries.

## APIs

All public APIs in this slice are `pub unsafe fn __msa_*` wrappers with `#[inline]`, `#[target_feature(enable = "msa")]`, `#[unstable(feature = "stdarch_mips", issue = "111198")]`, and usually `#[cfg_attr(test, assert_instr(...))]`. They expose stable Rust-callable names for LLVM/Rust MSA extern intrinsics declared earlier in the file.

Covered vector min/mod/multiply/count/logical/pack APIs:

- Minimums: `__msa_min_s_d`, `__msa_mini_s_{b,h,w,d}`, `__msa_min_u_{b,h,w,d}`, `__msa_mini_u_{b,h,w,d}`.
- Modulo: `__msa_mod_s_{b,h,w,d}` and `__msa_mod_u_{b,h,w,d}`. Docs warn divisor lanes of zero produce unpredictable results.
- Move and multiply/subtract: `__msa_move_v`, fixed-point `__msa_msub_q_{h,w}`, rounded `__msa_msubr_q_{h,w}`, integer `__msa_msubv_{b,h,w,d}`.
- Multiply: fixed-point `__msa_mul_q_{h,w}`, rounded `__msa_mulr_q_{h,w}`, integer `__msa_mulv_{b,h,w,d}`.
- Bit counts: `__msa_nloc_{b,h,w,d}`, `__msa_nlzc_{b,h,w,d}`, `__msa_pcnt_{b,h,w,d}`.
- Logical operations: `__msa_nor_v`, `__msa_nori_b`, `__msa_or_v`, `__msa_ori_b`, `__msa_xor_v`, `__msa_xori_b`.
- Packing: `__msa_pckev_{b,h,w,d}` and `__msa_pckod_{b,h,w,d}`.

Covered saturation/shuffle/shift/store/subtract APIs:

- Saturation: `__msa_sat_s_{b,h,w,d}` and `__msa_sat_u_{b,h,w,d}` with unsigned immediate widths 3, 4, 5, and 6 bits by element size.
- Set shuffle and slide: `__msa_shf_{b,h,w}`, GPR slide `__msa_sld_{b,h,w,d}`, immediate slide `__msa_sldi_{b,h,w,d}`.
- Left shifts: `__msa_sll_{b,h,w,d}` and `__msa_slli_{b,h,w,d}`.
- Splat: GPR-indexed `__msa_splat_{b,h,w,d}` and immediate `__msa_splati_{b,h,w,d}`.
- Arithmetic right shifts: `__msa_sra_{b,h,w,d}`, `__msa_srai_{b,h,w,d}`, rounded `__msa_srar_{b,h,w,d}`, and immediate rounded `__msa_srari_{b,h,w,d}`.
- Logical right shifts: `__msa_srl_{b,h,w,d}`, `__msa_srli_{b,h,w,d}`, rounded `__msa_srlr_{b,h,w,d}`, and immediate rounded `__msa_srlri_{b,h,w,d}`.
- Stores: `__msa_st_{b,h,w,d}` write vector contents to `*mut u8` with signed immediate offsets of 10, 11, 12, and 13 bits. The halfword/word/doubleword variants also assert offset alignment by 2, 4, and 8.
- Subtracts: signed saturated `__msa_subs_s_{b,h,w,d}`, unsigned saturated `__msa_subs_u_{b,h,w,d}`, mixed signed-from-unsigned `__msa_subsus_u_{b,h,w,d}`, unsigned-to-signed saturated `__msa_subsuu_s_{b,h,w,d}`, plain `__msa_subv_{b,h,w,d}`, immediate `__msa_subvi_{b,h,w,d}`.
- Shuffle and XOR tail: `__msa_vshf_{b,h,w,d}`, `__msa_xor_v`, `__msa_xori_b`.

Immediate wrappers use const generics plus `#[rustc_legacy_const_generics(...)]` so older call syntax can still map immediates into the expected operand positions. Range checks are performed with `static_assert_uimm_bits!` or `static_assert_simm_bits!`, and some store wrappers add modular alignment checks.

The test module visible in this chunk imports `crate::core_arch::{mips::msa::*, simd::*}`, `crate::mem`, and `stdarch_test::simd_test`. Each test is an `unsafe fn` annotated `#[simd_test(enable = "msa")]`. Covered tests exercise wrappers from the earlier part of the file through the beginning of max-immediate coverage: add/adds/addv/addvi, logical and/immediate and, absolute subtract/average, bit clear/insert/select/set/zero predicates, comparisons, copy/extract, division, dot-product and dot-product add/subtract, many floating-point comparisons/arithmetic/conversions, horizontal add/subtract, interleave/insert/load/ldi, multiply-add, and max/maxi signed APIs.

## Control Flow

The wrapper functions have deliberately flat control flow. A caller enters an unsafe public wrapper, immediate arguments are compile-time checked where applicable, vector operands are reinterpreted with `mem::transmute` where the LLVM intrinsic wants a different signedness or canonical vector type, and the wrapper tail-calls the corresponding `msa_*` extern intrinsic.

There are no loops, branches, local mutable state machines, or error returns in the public API section. Semantics are delegated to the hardware instruction selected by the intrinsic and validated in tests via `assert_instr`.

The test control flow is also linear. Each test constructs SIMD input vectors, constructs an expected SIMD vector or scalar result, calls one wrapper under `unsafe`, transmutes between public MSA vector aliases and test SIMD vector types, and uses `assert_eq!`. Several tests are commented out rather than conditionally branched at runtime, with FIXME notes for known backend issues.

## State

The wrappers are stateless. They do not allocate, mutate globals, or maintain Rust-side flags. Effects are limited to:

- CPU architectural MSA behavior from the underlying intrinsic.
- Memory writes for `__msa_st_{b,h,w,d}` through the caller-provided raw pointer plus immediate offset.
- Possible architecture/control-register effects are not introduced in this chunk; related control-register APIs are only visible in tests as commented-out test stubs from earlier wrappers.

The test module owns only local vector fixtures. It relies on the test harness enabling MSA and on `mem::transmute` preserving lane layout between `simd::*` vectors and MSA vector aliases.

## Dependencies

This chunk depends on definitions outside the line range:

- MSA vector aliases such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, unsigned variants, and floating variants are declared near the top of the file.
- The raw `msa_*` extern intrinsic declarations are earlier in the file; every wrapper in this chunk delegates to one of them.
- `mem::transmute`, `static_assert!`, `static_assert_uimm_bits!`, and `static_assert_simm_bits!` must be imported or macro-defined earlier.
- `assert_instr` in `cfg_attr(test, ...)` comes from stdarch test infrastructure and ties wrappers to exact MSA assembly mnemonics.
- `stdarch_test::simd_test` provides target-feature-gated execution for tests.
- LLVM/Rust backend support for MIPS MSA intrinsics and instruction selection is an external dependency; comments in tests cite backend gaps.

## Risks

- All public wrappers are unsafe and require execution only on CPUs/targets where MSA is available. The `target_feature` attribute enables codegen for the function but does not make arbitrary caller dispatch safe.
- `mem::transmute` is pervasive. Correctness depends on vector aliases having identical size, alignment, and lane ordering to the intrinsic ABI and test SIMD vector types.
- Immediate validation is compile-time only. Wrong bit-width macros or incorrect `rustc_legacy_const_generics` positions would silently target the wrong instruction operand or reject valid constants.
- `__msa_st_{b,h,w,d}` accept raw `*mut u8`; pointer validity, lifetime, aliasing, and effective address safety are entirely caller obligations. Only immediate range/alignment is checked by these wrappers.
- Modulo wrappers document unpredictable results for zero divisors but perform no lane checks.
- Some doc comments appear mechanically generated and contain typos, for example `i82i+1..2i`, `6432it`, duplicated `to`, and repeated `imm6` wording on non-6-bit shift immediates. These are documentation quality risks rather than direct codegen risks.
- The test section contains known disabled tests, including immediate signed 64-bit cases where comments say negative immediates lose sign in backend handling. Coverage gaps may hide regressions for those APIs.
- This chunk starts after earlier `min_s` wrappers and tests wrappers defined before this chunk, so local review alone cannot verify all called public APIs.

## Unresolved Cross-Chunk References

- The `__msa_min_s_{b,h,w}` wrappers immediately precede this chunk; only `__msa_min_s_d` is included here.
- The vector type definitions, extern intrinsic declarations, imports, and immediate assertion macros are all outside this chunk and must be covered by earlier chunk reports.
- The test module begins in this chunk but tests many APIs whose wrappers are earlier than line 6636.
- The chunk ends inside a commented-out `test_msa_maxi_s_d` block before `test_msa_maxi_u_b` and the rest of the tests, so later test coverage and module closure must be described by the following chunk.
- The full per-file picture needs later chunks to connect public wrappers after `__msa_xori_b` if any, and to reconcile all disabled tests and backend FIXME notes across the entire test module.


### chunk_32a406903d3a_0003 lines 15323-18403

# Chunk Research: chunk_32a406903d3a_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/mips/msa.rs`
Line range: 15323-18403

## Scope

This chunk is the final slice of `msa.rs` and is entirely inside the file's `#[cfg(test)] mod tests` block. It contains 173 active MIPS MSA SIMD tests, all declared as `unsafe fn test_msa_*` and annotated with `#[simd_test(enable = "msa")]`, plus two commented-out test cases tied to an LLVM immediate-sign bug.

The covered tests exercise wrapper intrinsics from `__msa_maxi_u_*` through `__msa_xori_b`. The intrinsic definitions and LLVM extern bindings are outside this chunk, earlier in the same file; this range only constructs vectors, calls the public wrappers, transmutes between test vector types and MSA vector types, and checks expected results with `assert_eq!`.

## APIs And Behaviors Covered

The active tests cover these intrinsic families:

- Max/min operations: unsigned immediate max, absolute-value minimum, signed/unsigned vector minimum, signed/unsigned immediate minimum.
- Remainder/modulo and move: signed and unsigned modulo across byte/halfword/word/doubleword lanes, plus `__msa_move_v`.
- Multiply/subtract and multiply: `msub_q`, `msubr_q`, `msubv`, `mul_q`, `mulr_q`, and `mulv`, including fixed-point-style rounded variants for halfword/word lanes.
- Bit counting and logical operations: `nloc`, `nlzc`, `nor_v`, `nori_b`, `or_v`, `ori_b`, `pcnt`, `xor_v`, and `xori_b`.
- Packing and permutation: `pckev`, `pckod`, `shf`, `sld`, `sldi`, `splat`, `splati`, and `vshf`.
- Shift operations: variable and immediate left shifts, arithmetic right shifts, arithmetic right shifts with rounding, logical right shifts, and logical right shifts with rounding.
- Saturation and subtraction: signed/unsigned saturation, signed and unsigned saturating subtract, mixed signed/unsigned saturating subtract variants, wrapping subtract, and immediate subtract.
- Store operations: `__msa_st_b`, `__msa_st_h`, `__msa_st_w`, and `__msa_st_d` write vector contents into stack arrays through raw `*mut u8` pointers.

The tests use `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u8x16`, `u16x8`, `u32x4`, and `u64x2` test vectors as lane-level expected-value fixtures. Calls to the actual MSA wrappers use `mem::transmute` to convert between those portable SIMD test-vector values and the MIPS-specific `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v16u8`, `v8u16`, `v4u32`, and `v2u64` types defined earlier in the file.

## Control Flow

Each active test follows a direct fixture pattern:

1. Build one to three input vectors or, for store tests, a vector plus a mutable stack array.
2. Build an expected result vector or expected array.
3. Call exactly one MSA wrapper intrinsic, often with a const generic immediate.
4. Convert the wrapper result back into the test vector type using `mem::transmute`.
5. Compare with `assert_eq!`.

There is no looping, branching, helper dispatch, or shared mutable fixture setup in this chunk. The only control-flow gating is provided by the `#[simd_test(enable = "msa")]` harness, which ensures these tests are compiled/run with the `msa` target feature. The file closes immediately after `test_msa_xori_b`, so this chunk also contains the closing brace for the test module and the source file.

## State And Data Effects

Most tests are pure with respect to Rust-visible state: they allocate local vector values, call an unsafe intrinsic wrapper, and compare the returned vector. State is limited to stack-local values.

The four store tests are the exception. They initialize local arrays of lane element type, pass `arr.as_mut_ptr() as *mut u8` to the corresponding store intrinsic with zero offset, and assert that the array contents match the input vector. These tests validate memory writes and depend on correct pointer casting, element layout, and byte ordering for MSA stores.

The tests intentionally include edge values such as `i8::MIN`, `i8::MAX`, `i16::MIN`, `i16::MAX`, `i32::MIN`, `i32::MAX`, `i64::MIN`, `i64::MAX`, `u8::MAX`, `u16::MAX`, `u32::MAX`, and `u64::MAX`. These fixtures target wraparound, signedness, saturation, rounding, and boundary-lane behavior.

## Dependencies

- The test module setup appears earlier in this file at `mod tests`; it imports `stdarch_test::simd_test` and the portable SIMD aliases used by the fixtures.
- `crate::mem` is imported near the top of the file and supplies the `mem::transmute` calls used throughout the tests.
- The MIPS-specific vector types and public wrapper intrinsics are defined earlier in `msa.rs`; the wrappers in turn call LLVM MIPS MSA intrinsics declared in the file's `unsafe extern "C"` block.
- The tests depend on the `stdarch_test` harness and an environment capable of compiling and executing MIPS MSA target-feature tests.
- Immediate-taking intrinsics are exercised through Rust const generic parameters such as `<5>`, `<-3>`, `<2>`, `<37>`, `<120>`, `<156>`, and `<216>`, so these tests also depend on wrapper-level immediate range enforcement outside this chunk.

## Risks And Invariants

- These are unsafe tests because the target intrinsics and transmute boundaries are unsafe. The key invariant is that each test vector type has the same lane count, lane width, and 128-bit layout as the MSA vector type it is transmuted into or out of.
- The fixture expectations encode lane ordering. Any change in vector construction order, MSA lane numbering, or endianness assumptions could make the expected vectors misleading.
- Store tests use raw byte pointers derived from typed arrays. They rely on valid stack storage, correct alignment accepted by the intrinsic, a zero offset, and no out-of-bounds write.
- Several tests check overflow-adjacent behavior: wrapping subtract, saturating subtract, saturation to signed/unsigned bounds, rounded shifts, and fixed-point multiply/subtract. These expected constants should be treated as semantic contract tests, not arbitrary examples.
- Immediate operands must stay in the valid range expected by the corresponding intrinsic wrapper and LLVM intrinsic. A wrong immediate width may fail compile-time validation or silently test a different machine instruction encoding.
- The commented FIXME blocks show known sensitivity around negative immediates for 64-bit target types. Re-enabling those tests without checking LLVM behavior would risk test failures unrelated to this Rust wrapper code.

## Unresolved Cross-Chunk References

- The chunk starts inside a commented-out `test_msa_maxi_s_d` block. The FIXME heading and first lines of that disabled test are in the previous chunk; this chunk only contains its tail comment and disabled assertion.
- The active tests depend on intrinsic definitions from lines before the test module, especially the wrappers beginning around `__msa_maxi_u_b` and continuing through `__msa_xori_b`.
- The exact implementation of `#[simd_test(enable = "msa")]`, the portable SIMD test aliases, and target-feature dispatch behavior are outside this source file.
- The disabled `test_msa_mini_s_d` block references LLVM review `D59884`; the underlying compiler behavior and whether it is still current are not resolved inside this chunk.
- Earlier tests in the same `mod tests` cover the first half of the MSA API. This chunk does not establish complete per-file test coverage by itself; it is only the tail test range.


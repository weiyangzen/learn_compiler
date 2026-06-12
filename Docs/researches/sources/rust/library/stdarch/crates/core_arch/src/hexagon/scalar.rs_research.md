# Research: sources/rust/library/stdarch/crates/core_arch/src/hexagon/scalar.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_19d9941fb316_0001: lines 1-7894
- chunk_2e8a554dfdf3_0002: lines 7895-12181

## Synthesized Findings

### chunk_19d9941fb316_0001 lines 1-7894

# Chunk Research: chunk_19d9941fb316_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/hexagon/scalar.rs`
Line range: 1-7894

## Scope

This chunk is the opening and first major implementation slice of the Rust `core_arch::hexagon::scalar` module. It contains the module documentation for Hexagon scalar intrinsics, the non-snake-case allowance needed for Qualcomm Q6 naming, the test-only `stdarch_test::assert_instr` import, one large unsafe LLVM intrinsic declaration block, and the first 542 public Rust wrappers.

The chunk covers scalar non-HVX Hexagon operations across arithmetic, bitwise, predicate, comparison, packed 32/64-bit lane operations, floating-point conversion and comparison, and most of the signed/unsigned multiply and complex-multiply wrapper families. The requested range ends cleanly after `Q6_P_vcmpyracc_PP_sat`; the following lines continue the same `M2` `vcmpy*` multiply group.

## APIs And Data Defined

- Module-level API contract:
  - `#![allow(non_snake_case)]` preserves Hexagon intrinsic names such as `Q6_P_and_PP` and `Q6_p_and_pp`, where uppercase/lowercase letters encode register classes.
  - All public wrappers in this chunk are `#[unstable(feature = "stdarch_hexagon", issue = "151523")]`.
  - Wrappers are `pub unsafe fn`, usually `#[inline(always)]`, and mostly carry test-only `#[cfg_attr(test, assert_instr(...))]` instruction assertions.
- Private backend declarations:
  - Lines 37-1840 define `unsafe extern "unadjusted"` LLVM declarations with `#[link_name = "llvm.hexagon.*"]`.
  - This chunk declares 901 private `hexagon_*` functions and 901 matching `link_name` attributes.
  - Visible LLVM families include `A2`, `A4`, `A5`, `A6`, `A7`, `C2`, `C4`, `F2`, `M2`, `M4`, `M5`, `M6`, `M7`, `S2`, `S4`, `S5`, `S6`, `Y2`, `Y4`, `Y5`, and `Y6`. The largest visible groups are `M2` multiply/complex multiply, `S2` shift/bitfield support, `A2` arithmetic/vector-lane arithmetic, and `F2` floating point.
- Public wrapper families visible in this range:
  - `A2`/`A4` arithmetic and logic wrappers: abs, add/sub, min/max, neg/not, and/or/xor, saturation, combine/split, rounding, sign/zero extension, scalar and packed 16-bit/32-bit lane arithmetic.
  - Predicate and compare wrappers: `Q6_p_*` and `Q6_R_cmp_*` forms for scalar, pair, byte/halfword/word vector-lane compare, predicate boolean composition, mux, mask, `any8`/`all8`, fast-corner, bounds, and TLB match operations.
  - Floating-point wrappers: conversions among integer, unsigned integer, single-precision, double-precision, class tests, ordered/unordered comparisons, FP immediates, add/sub, min/max, multiply, and fused multiply-add/sub variants visible through the `F2` group.
  - Multiply wrappers: integer multiply, multiply-accumulate, multiply-negative-accumulate, high/low halfword selector variants (`RhRh`, `RhRl`, `RlRh`, `RlRl`), signed/unsigned forms, saturation, rounding, `s1` left-shifted variants, 32-bit-result `Q6_R_*` and 64-bit pair-result `Q6_P_*` forms.
  - Packed/vector-in-register multiply wrappers: `vmpy*`, `vrmpy*`, `vdmpy*`, and complex `cmpy*`/`vcmpy*` forms begin in this chunk and continue beyond it.
- Immediate operands:
  - 55 visible wrappers use `#[rustc_legacy_const_generics(...)]` to retain the old stdarch immediate argument position ABI.
  - 57 visible immediate checks call `static_assert_simm_bits!` or `static_assert_uimm_bits!`; these validate signed or unsigned immediate width at compile time before passing constants to LLVM intrinsics.

## Control Flow

There is almost no dynamic control flow in this chunk. Each public function is a thin, unsafe wrapper around exactly one private `hexagon_*` declaration. The normal flow is:

1. A Rust caller invokes a `Q6_*` wrapper from `core_arch::hexagon::scalar`.
2. If the wrapper has const immediates, compile-time static assertions validate the immediate bit width.
3. The wrapper directly calls the corresponding private `hexagon_*` LLVM intrinsic declaration.
4. LLVM lowers the intrinsic name from `#[link_name]` to the target Hexagon instruction selected by the backend.

The only conditional compilation visible in this chunk is test-only: `#[cfg(test)] use stdarch_test::assert_instr;` and `#[cfg_attr(test, assert_instr(...))]` attributes. There are no loops, branches, allocations, pattern matches, panics at runtime, or error-handling paths in the generated wrappers.

## State And Data Effects

- The Rust code itself stores no module-level mutable state and defines no structs, enums, constants, or statics in this chunk.
- Effects are entirely the effects of the selected Hexagon instruction:
  - Arithmetic wrappers compute register results, including saturating and rounding variants whose overflow and rounding behavior is defined by the architecture/LLVM intrinsic.
  - Accumulate and negative-accumulate wrappers take an accumulator argument (`rx`, `rxx`) and return the new accumulated value; no Rust-side mutation occurs.
  - Predicate wrappers return predicate encodings as `i32`, while 64-bit register-pair wrappers use `i64`. The module docs state that uppercase `P` means 64-bit pair and lowercase `p` means predicate, and this convention is part of the API.
  - Floating-point wrappers operate on `f32`/`f64` at the Rust boundary but may use Hexagon-specific conversion, classification, comparison, fixup, and fused arithmetic semantics.
- The immediate assertions are compile-time state constraints: invalid constants should fail to compile before codegen rather than producing an invalid intrinsic call.

## Dependencies

- `sources/rust/library/stdarch/crates/core_arch/src/hexagon/mod.rs` exposes this file as the unstable public `scalar` module.
- `sources/rust/library/stdarch/crates/core_arch/src/macros.rs` provides `static_assert_simm_bits!` and `static_assert_uimm_bits!`, which this chunk relies on for const-immediate validation.
- Tests depend on `stdarch_test::assert_instr` under `cfg(test)` to check expected assembly mnemonics.
- Correct operation depends on LLVM Hexagon backend support for every declared `llvm.hexagon.*` intrinsic and on the target being built for Hexagon with any required CPU or target feature flags.
- The API is part of the unstable `stdarch_hexagon` feature and depends on Rust accepting internal attributes used here, including `#[rustc_legacy_const_generics]` and `extern "unadjusted"`.
- The module documentation links the semantics to the Hexagon V68 Programmer's Reference Manual, but this chunk does not embed the instruction semantics beyond doc comments, operand names, and LLVM intrinsic names.

## Risks And Invariants

- Wrapper-to-intrinsic mapping must be exact. Most bodies are mechanically similar, so a swapped suffix such as `hh`/`hl`, `s0`/`s1`, signed/unsigned, rounded/unrounded, saturating/non-saturating, or accumulator/non-accumulator would compile but expose the wrong instruction.
- Public names encode ABI and semantics. Case is meaningful: `Q6_P_*` pair-register wrappers and `Q6_p_*` predicate wrappers are distinct APIs even when names differ only by case.
- Argument order is a major invariant. Several public wrappers use argument names such as `rt, rs` to match instruction syntax while calling backend declarations in that same order; "normalizing" argument order could silently reverse subtract, compare, min/max, shift, or multiply lane semantics.
- Immediate-width checks must match instruction encoding. Too-wide checks accept values LLVM cannot encode; too-narrow checks reject valid intrinsics. Signed and unsigned immediates are intentionally separated through `IS*` and `IU*` const parameters.
- `unsafe extern "unadjusted"` and scalar types (`i32`, `i64`, `f32`, `f64`) must match LLVM's expected intrinsic ABI. Any type mismatch can become undefined behavior or codegen failure.
- Many functions have identical `assert_instr` mnemonics but different variants in doc comments and intrinsic names. Instruction-assert tests may not distinguish all suffix-level semantic errors unless operands or generated assembly forms differ enough.
- This file is generated or table-like code. Manual edits carry high regression risk because local repetition makes copy/paste mistakes hard to see in review.
- No visible wrapper in this chunk has a `#[target_feature]` gate despite the module docs mentioning version-specific intrinsics. If later chunks add feature-gated wrappers, reviewers must verify whether any declarations or wrappers in this chunk also require gating.

## Unresolved Cross-Chunk References

- Lines after 7894 continue the `M2` complex/vector multiply group with `Q6_P_vcmpyi_PP_sat`, `Q6_P_vcmpyr_PP_sat`, shifted variants, and additional scalar operations. This chunk should not be treated as a complete multiply-section boundary.
- The `unsafe extern "unadjusted"` block is complete within this chunk, but many declared backend intrinsics are not wrapped until later chunks, including shift, bitfield, cache, DMA, rotate, v67/audio, and v68-era wrappers.
- Target-feature gating, if any, for architecture-version-specific intrinsics must be audited in later chunks; this chunk only includes the documentation reference to feature gates.
- The actual definitions of `assert_instr` behavior and the compiletest expectations are outside this file, so test coverage strength cannot be fully assessed from this chunk.
- LLVM lowering, operand encoding constraints beyond immediate bit width, and exact saturation/rounding/FP behavior remain external to this Rust wrapper layer.


### chunk_2e8a554dfdf3_0002 lines 7895-12181

# Chunk Research: chunk_2e8a554dfdf3_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/hexagon/scalar.rs`
Line range: 7895-12181

## Scope Summary

This chunk is a dense block of public Rust wrappers for Hexagon scalar intrinsics. The exported APIs are all `#[unstable(feature = "stdarch_hexagon", issue = "151523")]`, almost all are `#[inline(always)]`, and each function maps a Q6-style intrinsic name to one LLVM Hexagon intrinsic declared earlier in the file. The block covers complex/vector multiply families, scalar and pair shifts, bitfield extraction/insertion, packing/shuffling/saturation helpers, cache and L2 fetch operations, rotate operations gated by V60, V62/V65/V66/V67/V68 architecture additions, double-precision floating-point helpers, V67 audio complex multiply operations, and V68 DMA control operations.

## APIs

The first section, lines 7902-8452, exposes M2 and M4 multiply/compare wrappers. Examples include `Q6_P_vcmpyi_PP_sat`, `Q6_P_vcmpyr_PP_sat`, their `s1` saturated variants, `Q6_P_vdmpyacc_PP_sat`, `Q6_R_vdmpy_PP_rnd_sat`, `Q6_P_vmpyhacc_RR`, `Q6_P_vmpyehacc_PP`, `Q6_P_vmpyhsuacc_RR_sat`, `Q6_R_vraddh_PP`, and complex rotate/complex multiply variants such as `Q6_P_vrcmpyiacc_PP_conj`, `Q6_P_vrcmpyr_PP_conj`, and `Q6_R_vrcmpys_PR_s1_rnd_sat`. These wrappers accept `i32` scalar registers and `i64` register-pair operands and return either packed `i64`, scalar `i32`, or, for accumulator forms, the updated accumulator type.

Lines 8353-8857 add boolean-combine, polynomial multiply, byte multiply, and rounded multiply APIs. They include accumulator forms such as `Q6_R_xorxacc_RR`, `Q6_R_andand_RR`, `Q6_R_orand_RR`, `Q6_P_pmpywxacc_RR`, `Q6_P_vpmpyhxacc_RR`, `Q6_P_vrmpywehacc_PP`, `Q6_P_vrmpywohacc_PP`, `Q6_P_xorxacc_PP`, `Q6_P_vdmpybsuacc_PP_sat`, `Q6_P_vmpybuacc_RR`, and non-accumulator forms like `Q6_P_pmpyw_RR`, `Q6_P_vrmpyweh_PP_s1`, `Q6_P_vrmpybsu_PP`, and `Q6_P_vrmpybu_PP`.

Lines 8869-10890 are mostly S2 shift, bit, extract/insert, shuffle, pack, align, saturate, and vector-lane helpers. Const-immediate APIs use const generics plus compile-time range checks, for example `Q6_R_addasl_RRI<const IU3>`, `Q6_P_asl_PI<const IU6>`, `Q6_R_asl_RI<const IU5>`, `Q6_P_asr_PI<const IU6>`, `Q6_R_clrbit_RI<const IU5>`, `Q6_R_extractu_RII<const IU5, const IU5_2>`, `Q6_P_insert_PII<const IU6, const IU6_2>`, `Q6_P_lsr_PI<const IU6>`, `Q6_R_setbit_RI<const IU5>`, `Q6_R_tableidxb_RII<const IU4, const IU5>`, `Q6_P_valignb_PPI<const IU3>`, and `Q6_P_vspliceb_PPI<const IU3>`. Register-shift and register-controlled variants include `Q6_P_asl_PR`, `Q6_R_asl_RR`, `Q6_P_asr_PR`, `Q6_R_asr_RR`, `Q6_P_lsl_PR`, `Q6_R_lsl_RR`, `Q6_P_lsr_PR`, and `Q6_R_lsr_RR`. Other exported helpers include `Q6_R_brev_R`, `Q6_P_brev_P`, `Q6_R_cl0_R`, `Q6_R_ct1_P`, `Q6_P_deinterleave_P`, `Q6_P_interleave_P`, `Q6_P_lfs_PP`, `Q6_P_packhl_RR`, `Q6_R_parity_PP`, `Q6_P_shuffeb_PP`, `Q6_R_vsathb_R`, `Q6_P_vsplath_R`, `Q6_P_vtrunewh_PP`, and zero/sign extension helpers.

Lines 10902-11342 contain S4/S5 ALU64, extract, parity, vector rotate, cross add/subtract, and narrow/saturating shift additions. Representative APIs are `Q6_R_add_add_RRI<const IS6>`, `Q6_R_add_asl_IRI<const IU8, const IU5>`, `Q6_R_and_lsr_IRI<const IU8, const IU5>`, `Q6_R_normamt_P`, `Q6_R_extract_RII<const IU5, const IU5_2>`, `Q6_P_extract_PII<const IU6, const IU6_2>`, `Q6_p_not_tstbit_RI<const IU5>`, `Q6_R_andor_RI<const IS10>`, `Q6_R_parity_RR`, `Q6_P_vrcrotate_PRI<const IU2>`, `Q6_P_vxaddsubh_PP_sat`, `Q6_P_vxsubaddw_PP_sat`, `Q6_R_vasrhub_PI_rnd_sat<const IU4>`, `Q6_R_popcount_P`, and `Q6_P_vasrh_PI_rnd<const IU4>`.

Lines 11353-11419 expose memory/cache-side effects through `Q6_dccleana_A`, `Q6_dccleaninva_A`, `Q6_dcfetch_A`, `Q6_dcinva_A`, `Q6_dczeroa_A`, `Q6_l2fetch_AR`, and `Q6_l2fetch_AP`. These wrappers return `()` and directly lower to Y-family LLVM intrinsics.

Lines 11433-12181 add target-feature-gated APIs. V60 rotate wrappers include `Q6_P_rol_PI<const IU6>`, `Q6_P_rolacc_PI`, `Q6_R_rol_RI<const IU5>`, and accumulator/and/or/xor variants. V62 wrappers include byte absolute differences and truncation/splat helpers such as `Q6_P_vabsdiffb_PP`, `Q6_P_vabsdiffub_PP`, `Q6_P_vsplatb_R`, `Q6_P_vtrunehb_PP`, and `Q6_P_vtrunohb_PP`. V65 adds `Q6_p_not_any8_vcmpb_eq_PP`. V66 adds double-precision add/sub, integer multiply-negative-accumulate, and `Q6_R_mask_II<const IU5, const IU5_2>`. V67 and V67 audio add `Q6_R_clip_RI`, `Q6_P_cround_PI`, `Q6_P_vclip_PI`, `Q6_P_dfmax_PP`, `Q6_P_dfmin_PP`, `Q6_P_dfmpyfix_PP`, `Q6_P_dfmpyhhacc_PP`, `Q6_P_dfmpylhacc_PP`, `Q6_P_dfmpyll_PP`, and complex word compare/multiply APIs such as `Q6_P_cmpyiw_PP`, `Q6_P_cmpyrwacc_PP_conj`, `Q6_P_vdmpywacc_PP`, and `Q6_R_cmpyrw_PP_conj_s1_rnd_sat`. V68 adds DMA/control operations `Q6_dmlink_AA`, `Q6_R_dmpause`, `Q6_R_dmpoll`, `Q6_dmresume_A`, `Q6_dmstart_A`, and `Q6_R_dmwait`.

## Control Flow

Control flow is intentionally flat. Each wrapper either:

- performs one or more compile-time immediate checks with `static_assert_uimm_bits!` or `static_assert_simm_bits!`, casts const generic immediates to `i32`, then calls one LLVM intrinsic; or
- immediately forwards all runtime operands to one LLVM intrinsic; or
- for cache/DMA routines, calls a side-effecting LLVM intrinsic and returns `()`.

There are no branches, loops, local mutable variables, trait calls, heap allocations, or error paths in this chunk. The behavioral branch point is compile-time only: invalid const generic immediate widths should fail compilation before the intrinsic call can be emitted.

## State

The chunk does not define or mutate Rust-level module state. Accumulator forms encode state explicitly in their first argument, such as `rxx`, `rx`, or `rxx: f64`, and return the updated register value. Predicate-returning APIs use `i32` for predicate results. Memory/cache operations and DMA controls are the only APIs with hidden machine state effects; they operate on address-like `i32` operands and rely entirely on the target intrinsic semantics for cache lines, L2 fetch state, or DMA state transitions.

## Dependencies

All public functions depend on earlier declarations in the same file's `unsafe extern "unadjusted"` block. The called symbols are LLVM Hexagon intrinsics with names such as `hexagon_M2_vcmpy_s0_sat_i`, `hexagon_M4_cmpyi_wh`, `hexagon_S2_asl_i_p`, `hexagon_S4_extract_rp`, `hexagon_Y2_dccleana`, `hexagon_S6_rol_i_p`, `hexagon_F2_dfadd`, `hexagon_M7_wcmpyrwc_rnd`, and `hexagon_Y6_dmwait`.

The chunk also depends on attributes and macros defined or imported outside the range:

- `#[cfg_attr(test, assert_instr(...))]` depends on `stdarch_test::assert_instr` imported under `#[cfg(test)]`.
- `#[unstable(feature = "stdarch_hexagon", issue = "151523")]` depends on Rust's unstable feature gating in the standard library source.
- `#[cfg_attr(target_arch = "hexagon", target_feature(enable = "..."))]` gates V60/V62/V65/V66/V67/V68 and `audio` instructions only when compiling for Hexagon.
- `#[rustc_legacy_const_generics(...)]` preserves legacy intrinsic call ordering for const generic immediate operands.
- `static_assert_uimm_bits!` and `static_assert_simm_bits!` are required for const generic immediate range validation and are defined outside this chunk.

## Risks

The main correctness risk is wrapper-to-intrinsic mismapping. Since most functions are one-line forwards, a wrong intrinsic symbol, wrong argument order, wrong return type, or missing `_conj`, `_sat`, `_rnd`, `_s1`, `_acc`, or `_nopack` distinction would silently expose the wrong machine instruction. Argument-order risk is visible in APIs whose documentation lists operands in an order that differs from parameter names, such as `Q6_P_vabsdiffb_PP(rtt, rss)` and shuffle helpers taking `(rtt, rss)`.

Const-immediate wrappers depend on the correct width and signedness checks. Several APIs have two immediates with different naming conventions, such as `IU5` plus `IU5_2`, or signed immediates like `IS6` and `IS10`; using the wrong macro or width would permit invalid encodings or reject valid ones.

Architecture gating is another risk. V60/V62/V65/V66/V67/V67-audio/V68 functions are present in the same module as baseline wrappers, so missing or incorrect `target_feature` attributes could allow code generation for unavailable instructions or make available instructions inaccessible. The `audio` feature combination in `target_feature(enable = "v67,audio")` is especially sensitive because it represents an extension pair rather than a single version.

The cache and DMA wrappers are `unsafe` and side-effecting despite having no Rust-level safety checks. Callers must supply valid target-specific address/state operands and obey ordering requirements that are not represented by the Rust signatures.

Test assertions cover many instruction mnemonics through `assert_instr`, but this chunk does not show data-value tests. Mnemonic-only tests may not detect wrong lane semantics, swapped operands, wrong saturation or rounding mode, or use of the wrong but same-mnemonic intrinsic variant.

## Unresolved Cross-Chunk References

The declarations of every `hexagon_*` intrinsic called here are outside this line range, mostly near the top of `scalar.rs`; this chunk assumes their Rust signatures and `#[link_name]` mappings are correct.

The definitions of `static_assert_uimm_bits!` and `static_assert_simm_bits!` are outside this chunk. Their exact failure mode and compile-time behavior must be checked in another chunk.

Earlier and later parts of `scalar.rs` likely contain adjacent Q6 wrapper families. Whole-file review is needed to confirm there are no duplicate exported names, missing instruction families between chunks, or inconsistent naming for register-pair (`P`), scalar (`R`), predicate (`p`), and address (`A`) suffixes.

The chunk starts in the middle of the source file with no local module boundary and ends at the final V68 DMA wrapper. Cross-chunk synthesis should connect this block with the file header, extern declarations, macro definitions, and any previous scalar wrappers to explain the full module contract.


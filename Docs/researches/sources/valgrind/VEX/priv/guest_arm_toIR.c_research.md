# Research: sources/valgrind/VEX/priv/guest_arm_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bd0add7e8cc1_0001: lines 1-7297
- chunk_466d4e212882_0002: lines 7298-14599
- chunk_738789544937_0003: lines 14600-21389
- chunk_8c6adb3b176e_0004: lines 21390-23891

## Synthesized Findings

### chunk_bd0add7e8cc1_0001 lines 1-7297

# Chunk Research: chunk_bd0add7e8cc1_0001

Source path: `sources/valgrind/VEX/priv/guest_arm_toIR.c`
Line range: 1-7297

## Scope

This chunk is the opening 7,297 lines of Valgrind VEX's ARM guest-to-IR translator. It contains file licensing and translator notes, global per-instruction translation state, low-level ARM/Thumb decode helpers, guest-state register accessors, condition-code and APSR helpers, ARM shifter/effective-address helpers, and the first large block of NEON data-processing decoders.

The chunk is not a complete translation unit by itself. It ends inside `dis_neon_data_2reg_misc`, specifically in the `VUZP` branch after the completed `VSWP` and `VTRN` cases. Later chunks must contain the remainder of two-register miscellaneous NEON decoding, the higher-level ARM/Thumb instruction dispatchers, block translation entry points, and any test-only code near the file tail.

## APIs And Local Helpers

- Global translator state:
  - `host_endness` controls VFP single-register lane offset decisions.
  - `guest_R15_curr_instr_notENC` tracks the decoded guest address for PC-relative semantics and side exits.
  - `__curr_is_Thumb` gates ARM-only versus Thumb-only helper use.
  - `irsb` is the current IR superblock receiving generated statements.
  - `r15written`, `r15guard`, and `r15kind` record implicit ARM writes to `r15` so the enclosing decoder can emit a branch after translating an instruction.
- Debug and assertion macros:
  - `DIP` and `DIS` emit trace disassembly when `VEX_TRACE_FE` is enabled.
  - `ASSERT_IS_THUMB` and `ASSERT_IS_ARM` enforce mode-specific helper usage.
- Decode and bit utilities:
  - `getUIntLittleEndianly`, `getUShortLittleEndianly`, `ROR32`, `popcount32`, `setbit32`.
  - `BITS2` through `BITS12` and `SLICE_UInt` assemble and extract instruction fields.
- IR construction helpers:
  - `mkU64`, `mkU32`, `mkU8`, `mkU128`, `mkexpr`, `unop`, `binop`, `triop`, `loadLE`, `storeLE`, `storeGuardedLE`, `loadGuardedLE`, `stmt`, `assign`, `newTemp`, `align4if`, and `genROR32`.
  - `get_FAKE_roundingmode` supplies `Irrm_NEAREST` for vector floating-point primops that require an IR rounding-mode argument.
- Guest register accessors:
  - Integer registers: `integerGuestRegOffset`, `llGetIReg`, `getIRegA`, `getIRegT`, `llPutIReg`, `putIRegA`, `putIRegT`, `isBadRegT`.
  - NEON/VFP registers: `doubleGuestRegOffset`, `llGetDReg`, `getDReg`, `llPutDReg`, `putDReg`, `llGetDRegI64`, `getDRegI64`, `llPutDRegI64`, `putDRegI64`, `quadGuestRegOffset`, `llGetQReg`, `getQReg`, `llPutQReg`, `putQReg`, `floatGuestRegOffset`, `llGetFReg`, `llGetFReg_up_to_64`, `llPutFReg`, `llPutFReg_up_to_64`, `putFReg`.
  - Misc state: `putMiscReg32`, `get_ITSTATE`, `put_ITSTATE`, `get_QFLAG32`, `put_QFLAG32`, `or_into_QFLAG32`, `put_GEFLAG32`, `get_GEFLAG32`, GE flag fanout helpers, `mk_get_IR_rounding_mode`.
- Condition and flag APIs:
  - `name_ARMCondcode`/`nCC` for trace names.
  - `mk_armg_calculate_condition_dyn`, `mk_armg_calculate_condition`, `mk_armg_calculate_flag_c`, `mk_armg_calculate_flag_v`, `mk_armg_calculate_flags_nzcv`, and `mk_armg_calculate_flag_qc` wrap helper calls from `guest_arm_defs.h`.
  - `setFlag_QC`, `setFlags_D1_D2_ND`, `setFlags_D1_D2`, `setFlags_D1_ND`, and `setFlags_D1` update lazy condition-code thunks or sticky QC state.
  - `synthesise_APSR` and `desynthesise_APSR` bridge between architectural APSR bits and VEX's split NZCV/Q/GE representation.
- Side-exit and illegal-instruction helpers:
  - `mk_skip_over_A32_if_cond_is_false`, `mk_skip_over_T16_if_cond_is_false`, `mk_skip_over_T32_if_cond_is_false`.
  - `gen_SIGILL_T_if_nonzero`, `gen_SIGILL_T_if_in_but_NLI_ITBlock`, `gen_SIGILL_T_if_in_ITBlock`.
- Arithmetic and addressing helpers:
  - `armUnsignedSatQ`, `armSignedSatQ`, signed overflow predicates for add/sub, shift-result/carry helpers for LSL/LSR/ASR/ROR by immediate or register, `mk_shifter_operand`, and ARM effective-address builders for immediate and register offsets.
  - `mk_convert_IRCmpF64Result_to_NZCV`, `thumbExpandImm`, `thumbExpandImm_from_I0_I1`, `compute_ITSTATE`, `gen_BITREV`, `gen_REV`, and `gen_REV16`.
- NEON decoders visible in this chunk:
  - Register-number extraction: `get_neon_d_regno`, `get_neon_n_regno`, `get_neon_m_regno`.
  - Small families: `dis_neon_vext`, `binop_w_fake_RM`, `dis_neon_vtb`, `dis_neon_vdup`.
  - Large families: `dis_neon_data_3same`, `dis_neon_data_3diff`, `dis_neon_data_2reg_and_scalar`, `dis_neon_data_2reg_and_shift`, and the beginning of `dis_neon_data_2reg_misc`.

## Control Flow

Translation helpers append VEX IR to the current global `irsb` via `stmt` and `assign`. Most helpers are expression builders with assertions on instruction mode, register ranges, IR types, and legal instruction encodings. A `False` return from a decoder means "not this encoding" or "undefined/unimplemented encoding"; several NEON decoders explicitly allow dead temporary assignments on failed paths because later IR optimization removes them.

Register reads follow ARM architectural PC semantics:

1. Raw `llGetIReg(15)` reads `guest_R15T`.
2. ARM-mode `getIRegA(15)` returns `guest_R15_curr_instr_notENC + 8`.
3. Thumb-mode `getIRegT(15)` returns `guest_R15_curr_instr_notENC + 4`.

Integer ARM writes to `r15` flow through `putIRegA`. The helper writes the register conditionally or unconditionally and records `r15written`, `r15guard`, and `r15kind`; the enclosing ARM decoder outside this chunk is expected to turn that recorded write into a branch. Thumb `putIRegT` rejects writes to `r15` in this helper path.

Condition handling is lazy. Arithmetic decoders set `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`; later condition checks call `armg_calculate_condition` or flag-specific helpers. Conditional updates use `IRExpr_ITE` or guarded memory statements with `guardT`, where `IRTemp_INVALID` means unconditional.

Thumb IT handling maintains a non-ARM-ARM internal `guest_ITSTATE` shift-register encoding. The SIGILL helpers temporarily back out `ITSTATE` before generating precise illegal-instruction exits, then restore the new value for fall-through IR.

NEON decoding follows ARM ARM categories:

- `dis_neon_vext`, `dis_neon_vtb`, and `dis_neon_vdup` decode special vector extract/table/duplicate forms.
- `dis_neon_data_3same` is a large switch on `A`, `B`, `C`, `U`, `Q`, and element `size`, covering same-width vector arithmetic, logical, compare, shift-by-vector, min/max, absolute-difference, multiply, pairwise, and vector floating-point operations.
- `dis_neon_data_3diff` handles widening, narrowing, absolute-difference-long, multiply-long, and saturating doubling multiply-long forms, generally converting D-register inputs to Q-register results.
- `dis_neon_data_2reg_and_scalar` matches scalar-lane multiply and multiply-accumulate encodings using `INSN` field extraction and lane duplication.
- `dis_neon_data_2reg_and_shift` decodes immediate shift, rounding shift, shift-accumulate, insert, saturating shift, narrowing, widening, and fixed/floating conversion forms.
- `dis_neon_data_2reg_misc` begins by decoding reverse, pairwise-add-long, count/negate/absolute/compare-with-zero, swap, and transpose forms. The function is incomplete in this chunk.

## State And Data Effects

- Generated IR mutates `VexGuestARMState` fields through `IRStmt_Put`, including general registers, VFP/NEON D/Q storage, `guest_FPSCR`, `guest_ITSTATE`, `guest_QFLAG32`, `guest_GEFLAG*`, and lazy CC fields.
- Memory helper effects are explicit little-endian loads/stores. Guarded loads and stores are expressed as `IRStmt_LoadG` and `IRStmt_StoreG`; unconditional guarded-load fast paths manually select load width and extension.
- Saturating integer and NEON operations set sticky Q/QC state through `or_into_QFLAG32`, `setFlag_QC`, or direct FPSCR updates. QC detection often compares saturating results to unsaturated results, or checks special minimum-value multiply cases.
- GE flags are stored as four separate zero-or-nonzero fields rather than a packed APSR nibble. Synthesis and desynthesis pack/unpack bits 16-19.
- NEON operations write D or Q registers through `putDRegI64`/`putQReg`, respecting `condT` for Thumb IT conditional execution. Some instructions such as `VBSL`, `VBIT`, `VBIF`, `VPADAL`, multiply-accumulate, shift-accumulate, `VSWP`, and `VTRN` read the old destination before writing it.
- Floating-point vector operations use VEX floating-point primops, sometimes with fake nearest rounding, and do not model all FPSCR rounding modes in this visible chunk.
- Trace output is side-effect-free with respect to translated guest semantics but depends on `vex_traceflags`.

## Dependencies

- VEX public and private headers:
  - `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `libvex_guest_arm.h`.
  - `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, `guest_arm_defs.h`.
- Guest state layout:
  - `VexGuestARMState` field offsets from `libvex_guest_arm.h` are hard-coded through `offsetof` macros. Any layout or type change must remain consistent with `IRExpr_Get`/`IRStmt_Put` types used here.
- IR APIs and opcodes:
  - Constructors such as `IRExpr_Const`, `IRExpr_Load`, `IRStmt_WrTmp`, `IRStmt_Put`, `IRStmt_Exit`, `IRExpr_ITE`, `IRStmt_LoadG`, `IRStmt_StoreG`, `mkIRExprCCall`, and many `Iop_*` scalar/vector primops.
- ARM helper calls:
  - `armg_calculate_condition`, `armg_calculate_flag_c`, `armg_calculate_flag_v`, `armg_calculate_flags_nzcv`, and `armg_calculate_flag_qc` are external helper functions declared through ARM guest definitions.
- Runtime/global services:
  - `vassert`, `vpanic`, `vex_printf`, `vex_sprintf`, `ppIROp`, `addStmtToIRSB`, `newIRTemp`, `typeOfIRExpr`, `typeOfIRTemp`, `isPlausibleIRType`, and `toUInt`.
- Later code outside this chunk must call these helpers from actual ARM, Thumb, and NEON top-level dispatchers and must consume the recorded `r15written` state.

## Risks And Invariants

- Mode invariants are critical. ARM helpers assume ARM PC bias and 4-byte alignment; Thumb helpers assume Thumb PC bias, low-bit encoded continuation addresses, and ITSTATE handling.
- `r15written` supports only one implicit PC write per instruction path. `putIRegA` asserts no competing `r15` update has already been recorded.
- Lazy CC helpers require `ARMG_CC_OP_*` values to fit in the low 4 bits because condition and operation are packed into one helper argument.
- Shifter carry outputs must be zero in bits 31:1. Comments state that both IR optimizations and slow-path flag helpers depend on this.
- Some helpers read old flags or guest registers and are explicitly unsafe after writes to guest state for the same instruction. Decoders must compute such operands before emitting architectural `PUT`s.
- `floatGuestRegOffset` only supports little-endian host behavior; the big-endian branch asserts. The file comments also call out VFP endianness as not fully thought through.
- `setFlags_D1_D2_ND` appears to call `typeOfIRTemp(irsb->tyenv, t_dep1 == Ity_I32)` rather than comparing `typeOfIRTemp(..., t_dep1)` to `Ity_I32`; this is visible chunk-local risk unless it is masked by macro typing or historical build behavior.
- Several VFP/NEON paths use fake nearest rounding, so exact FPSCR rounding-mode behavior is not uniformly modeled in this chunk.
- Immediate shift/narrowing code has edge cases where `shift_imm == 0` interacts with `mkU8(shift_imm - 1)` in rounding paths. Some branches special-case zero, but not every nearby path is obviously guarded by local inspection.
- Many NEON legality checks return `False` for invalid register pairing, unsupported `size`, or undefined encodings. Since some temporaries may already have been assigned, callers must treat a false decode as failed and rely on IR cleanup for abandoned temporaries.
- Saturating/QC logic is hand-built from comparisons, masks, and unsaturated equivalents. Bugs here would silently corrupt FPSCR/Q flag behavior while leaving vector result values apparently correct.
- The report range ends inside `dis_neon_data_2reg_misc`, so no whole-function control-flow guarantee can be made for that decoder from this chunk alone.

## Unresolved Cross-Chunk References

- The completion of `dis_neon_data_2reg_misc` starts after line 7297. The `VUZP` case is opened at this boundary and its writes, remaining cases, and final return behavior are outside this chunk.
- Top-level ARM and Thumb instruction translation functions that initialize globals, call these helpers, advance ITSTATE, handle `r15written`, and return `DisResult` are outside this chunk.
- NEON immediate, load/store, element, and dispatcher functions are outside this chunk; this range only covers several data-processing subdecoders.
- The implementation of ARM helper functions in `guest_arm_helpers.c` or related files is required to validate lazy CC/QC semantics.
- Tests or validation harnesses referenced in comments near the bottom of the file are outside the requested range.
- File-level limitations in the opening comment mention Thumb SVC ITSTATE correctness, VFP Thumb load/store ITSTATE rollback, and exception semantics for multi-register transfers; the relevant instruction bodies are not visible in this chunk.


### chunk_466d4e212882_0002 lines 7298-14599

# Chunk Research: chunk_466d4e212882_0002

Source: `sources/valgrind/VEX/priv/guest_arm_toIR.c` lines 7298-14599.

This chunk covers the tail of the ARMv7-and-below NEON data-processing decoder, NEON structure load/store helpers and dispatch, the complete ARM/Thumb v6 media decoder, the beginning and most of the ARMv8 decoder, the shared ARM/Thumb LDM/STM IR helper, and the first VFP CP10/CP11 decoder cases. The line range starts inside an already-open NEON two-register miscellaneous switch and ends inside `decode_CP10_CP11_instruction`, immediately after the first `fmrx/fmxr` test falls through.

## APIs and Entry Points

- `ppNeonImm`, `ppNeonImmType`, and `DIPimm` format NEON modified immediates for debug output. They are trace-only helpers that use `vex_printf` behind `vex_traceflags & VEX_TRACE_FE`.
- `dis_neon_data_1reg_and_imm(UInt theInstr, IRTemp condT)` decodes Advanced SIMD one-register-and-immediate forms: `VMOV`, `VMVN`, `VORR`, and `VBIC` immediate.
- `dis_neon_data_processing(UInt theInstr, IRTemp condT)` is the local NEON data-processing router. It delegates to `dis_neon_data_3same`, `dis_neon_data_1reg_and_imm`, `dis_neon_data_2reg_and_shift`, `dis_neon_data_3diff`, `dis_neon_data_2reg_and_scalar`, `dis_neon_vext`, `dis_neon_data_2reg_misc`, `dis_neon_vtb`, and `dis_neon_vdup`.
- `mk_neon_elem_load_to_one_lane` and `mk_neon_elem_store_from_one_lane` generate lane load/store IR for VLDn/VSTn single-lane forms after callers have already handled conditionalization.
- `math_DEINTERLEAVE_2`, `math_INTERLEAVE_2`, `math_PERM_8x8x3`, `math_DEINTERLEAVE_3`, `math_INTERLEAVE_3`, `math_DEINTERLEAVE_4`, and `math_INTERLEAVE_4` are IR construction helpers for VLD2/VST2, VLD3/VST3, and VLD4/VST4 structure layout conversions. They produce or consume 64-bit D-register fragments using VEX lane permutation/interleave operations.
- `dis_neon_load_or_store(UInt theInstr, Bool isT, IRTemp condT)` decodes NEON structure load/store instructions for both ARM and Thumb encodings after top-level reformatting.
- `decode_NEON_instruction_ARMv7_and_below(DisResult* dres, UInt insn32, IRTemp condT, Bool isT)` is the NEON top-level dispatcher for ARMv7 and below. It distinguishes data-processing versus load/store encodings and rewrites Thumb bit layouts to ARM-shaped encodings before delegating.
- `decode_V6MEDIA_instruction(DisResult* dres, UInt insnv6m, IRTemp condT, ARMCondcode conq, Bool isT)` is a large linear recognizer for ARMv6 media/DSP instructions in both ARM and Thumb encodings.
- `breakupV128to32s(IRTemp t128, IRTemp* t3, IRTemp* t2, IRTemp* t1, IRTemp* t0)` splits a V128 temporary into four I32 temporaries for dirty helper call ABI use.
- `decode_V8_instruction(DisResult* dres, UInt insnv8, IRTemp condT, Bool isT, IRTemp old_itstate, IRTemp new_itstate)` decodes selected ARMv8 instructions: crypto/SHA/PMULL-style NEON, acquire/release and exclusive memory operations, VSEL, VRINT, VCVT, and numeric min/max variants.
- `mk_ldm_stm(Bool arm, UInt rN, UInt bINC, UInt bBEFORE, UInt bW, UInt bL, UInt regList)` emits IR for ARM and Thumb32 integer LDM/STM forms once validation and conditional side exits have already been done by the caller.
- `decode_CP10_CP11_instruction(DisResult* dres, UInt insn28, IRTemp condT, ARMCondcode conq, Bool isT)` begins in this chunk and decodes VFP coprocessor instructions. Visible cases include `FLDMX/FSTMX`, `FLDMD/FSTMD`, and the first part of `FMRX/FMXR`.

## NEON Data Processing

The chunk begins mid-case in `dis_neon_data_2reg_misc`, completing `VTRN` for non-Q 32-bit lanes and then covering `VUZP`, `VZIP`, `VMOVN`, `VQMOVN/VQMOVUN`, `VSHLL`, half/single `VCVT`, reciprocal estimate instructions, reciprocal square-root estimate instructions, and FP/integer `VCVT`.

The control pattern is table-driven by bit fields already extracted before this chunk: `B`, `size`, `Q`, `F`, `dreg`, and `mreg`. Most valid decodes choose a VEX `IROp`, allocate one or more `IRTemp`s, build the value with `assign`, then commit with `putQReg` or `putDRegI64` under `condT`. Unsupported encodings return `False`; impossible internal states call `vassert(0)`.

The narrowing cases update architectural Q state. `VQMOVN/VQMOVUN` computes both saturating and plain narrowing results, compares them through `setFlag_QC`, writes the saturated D result, and prints the selected mnemonic. `VSHLL` rejects Q-form and odd destination D-register encodings, widens a D register to Q and shifts by the element width. The half/single `VCVT` block currently contains an unconditional `vassert(0); // ATC`, so it is intentionally unreachable despite having implementation below it.

`dis_neon_data_1reg_and_imm` expands ARM modified immediates according to `cmode` and `op_bit`, supports scalar replication and FP immediate encoding, then emits 64-bit or 128-bit immediate expressions. It handles move/not immediate directly; ORR/BIC first reads the old destination into a temporary and combines it with the immediate. Its immediate expansion and debug formatting use parallel but separate logic, which is a maintenance risk if one changes without the other.

`dis_neon_data_processing` is a pure router. It performs no IR generation itself except by delegated functions. Its main state is the bit-classification of `A`, `B`, `C`, and `U`, and the routing order matters because overlapping NEON encoding classes are resolved by the first satisfied predicate.

## NEON Loads and Stores

The NEON memory section is explicitly designed to sidestep conditional memory exceptions. In Thumb mode, `condT` must be valid; in ARM mode it must be invalid because ARM NEON instructions are unconditional. For Thumb NEON memory operations, `dis_neon_load_or_store` calls `mk_skip_over_T32_if_cond_is_false(condT)` before generating ordinary unguarded memory IR.

The element lane helpers use `loadLE`/`storeLE` and VEX `SetElem*`/`GetElem*` operations for 8-, 16-, and 32-bit lanes. They iterate from the base D register through `N` additional structure elements using `inc`, and compute byte offsets from the lane size. These helpers assume the caller has already validated lane index, register span, and conditionalization.

The deinterleave/interleave helpers implement memory layout conversion for structure loads/stores:

- VLD2/VST2 use direct VEX interleave/cat primitives for 8-, 16-, and 32-bit lanes.
- VLD3/VST3 use direct expressions for 16/32-bit lanes and `math_PERM_8x8x3` descriptor tables for byte lanes.
- VLD4/VST4 decompose the transformation into staged interleaves at progressively larger lane widths.

All of these helpers assume little-endian guest memory layout. They encode that assumption in comments and in the choice/order of VEX lane operations. The generated IR is tightly dependent on VEX vector lane ordering.

`dis_neon_load_or_store` recognizes three classes: lane load/store, duplicate-to-all-lanes load, and multiple-structure load/store. It computes `N`, `size`, `inc`, `regs`, and register span constraints from `fB`, `bA`, and instruction bits. For multiple-structure forms, it loads/stores raw D registers for VLD1/VST1 and uses the math helpers for VLD2/VST2, VLD3/VST3, and VLD4/VST4. Writeback uses either fixed transfer size when `rM == 13` or `initialRm` otherwise, and writes via `putIRegT` or `putIRegA` depending on mode.

`decode_NEON_instruction_ARMv7_and_below` makes the ARM/Thumb split explicit. ARM data processing and memory patterns are passed through directly. Thumb data processing and memory patterns are reformatted into the ARM bit layout before delegation. It does not use `dres` in the visible code, but keeps it in the signature for top-level decode uniformity and potential callees.

## V6 Media Decoder

`decode_V6MEDIA_instruction` is a long sequence of independent decode blocks. Each block extracts candidate registers and subfields into sentinel values, sets `gate` only when the ARM or Thumb bit pattern and register constraints are valid, generates IR when `gate` is true, prints the mnemonic, returns `True`, and otherwise falls through to the next block. At the end it returns `False` if nothing matched.

Visible instruction families include:

- Halfword multiply and multiply-accumulate forms: `SMULBB/BT/TB/TT`, `SMULWB/WT`, `SMLABB/BT/TB/TT`, `SMLALBB/BT/TB/TT`, `SMLAWB/WT`, `SMUAD/SMUADX`, `SMSAD/SMSADX`, `SMLAD/SMLADX`, `SMLSD/SMLSDX`, `SMLALD/SMLALDX`, `SMLSLD/SMLSLDX`, and `SMMLS/SMMLSR`.
- Packing, extension, selection, and sum-of-absolute-difference forms: `PKHBT/PKHTB`, `UXTAB16`, `SXTAB16`, `SEL`, `USAD8`, and `USADA8`.
- Saturating scalar and halfword forms: `USAT`, `SSAT`, `USAT16`, `SSAT16`, `QADD`, `QDADD`, `QSUB`, `QDSUB`, and many signed/unsigned parallel saturating variants.
- Parallel add/subtract families on 8- and 16-bit lanes: `UADD`, `SADD`, `USUB`, `SSUB`, `QADD`, `QSUB`, `UQADD`, `UQSUB`, `UHADD`, `SHADD`, `UHSUB`, `SHSUB`, and cross-lane `SASX`, `UASX`, `SSAX`, `USAX`, plus halving and saturating variants.

State writes are mostly integer register writes via `putIRegT`/`putIRegA`. Q flag updates use `or_into_QFLAG32` with helper expressions such as `signed_overflow_after_Add32`, `signed_overflow_after_Sub32`, `armSignedSatQ`, and `armUnsignedSatQ`. GE flags are set through `set_GE_32_10_from_bits_31_15`, `set_GE_3_2_1_0_from_bits_31_23_15_7`, `put_GEFLAG32`, and read by `SEL` through `get_GEFLAG32`.

The function depends heavily on correct ARM-vs-Thumb register exclusion. Thumb uses `isBadRegT` to reject r13/r15 in many blocks. ARM generally rejects r15 but often allows r13. Some multi-register instructions also reject aliasing, such as distinct high/low accumulator registers. Debug output uses `nCC(conq)` for ARM condition suffixes and suppresses Thumb conditions by requiring `conq == ARMCondAL`.

## ARMv8 Decoder

`breakupV128to32s` supports the dirty helper ABI by extracting V128 into high/low 64-bit halves and then four I32 words. It asserts that all output pointer slots begin as `IRTemp_INVALID`.

`decode_V8_instruction` asserts mode-specific ITSTATE arguments. For ARM, it derives `conq` from instruction bits and asserts that NV/AL encodings are unconditional while other condition codes must have a valid `condT`. For Thumb, it expects valid old/new ITSTATE temps and uses `gen_SIGILL_T_if_in_ITBlock` for instructions documented as illegal in IT blocks.

The crypto/SHA/PMULL blocks decode AES (`AESE`, `AESD`, `AESMC`, `AESIMC`), SHA three-register forms, SHA two-register forms, `SHA1H`, and `VMULL.P64`. These are implemented with `unsafeIRDirty_1_N` calls to `armg_dirtyhelper_*` helpers after breaking vector operands into 32-bit arguments. Results are V128 and written back with `putQReg`. These paths intentionally create unconditional IR after SIGILL/IT handling because the instructions are unconditional in their accepted encodings.

The memory model blocks decode acquire/release loads/stores (`LDA`, `LDAB`, `LDAH`, `STL`, `STLB`, `STLH`) and exclusive acquire/release forms (`LDAEX*`, `STLEX*`). The non-exclusive acquire/release forms use `loadGuardedLE`/`storeGuardedLE` with unconditional fences. Comments state that unconditional fences may be over-conservative for conditional ARM cases but preserve correctness. The exclusive forms side-exit around failed conditions, then use `IRStmt_LLSC` for load-linked/store-conditional transactions, with `IRStmt_MBE(Imbe_Fence)` before or after as appropriate. Several comments mark little-endian assumptions.

The floating-point/vector ARMv8 blocks cover `VSEL`, multiple `VRINT` families, `VCVT{A,N,P,M}`, `VMAXNM/VMINNM`, and vector F32 forms for D/Q registers. Some forms can be conditional and use `putDReg`/`putFReg` with `condT`; other NV-space/Thumb-not-in-IT forms generate unconditional low-level register writes after IT checks. Rounding mode handling notes visible semantic compromises: nearest-away vs nearest-even is collapsed to `Irrm_NEAREST`, and `VRINTX` does not signal inexactness.

## Shared LDM/STM Helper

`mk_ldm_stm` emits IR for integer block transfers after decode-time validation. It first captures old `Rn`, uses the possibly misaligned value directly as the anchor, counts registers, and applies writeback before transfers for decrementing modes and after transfers for incrementing modes. The early decrement writeback is intentional to keep stack extension logic correct if a push faults.

The helper builds explicit arrays of transfer registers and offsets. When the base register is in the transfer list without writeback, it reorders the transfer so base loads happen last and base stores happen first. For `LDMIA sp!, {..., pc}` it marks the jump kind as `Ijk_Ret`. Loads use `putIRegA` for ARM, but Thumb loads use `llPutIReg` because `putIRegT` refuses writes to r15 and LDM can load the PC. Stores use old `Rn` if the base register itself is being stored.

## VFP Decoder Fragment

The visible beginning of `decode_CP10_CP11_instruction` asserts the low 28-bit caller contract and mode-specific condition-code convention. It then decodes VFP load/store multiple forms:

- `FLDMX/FSTMX`, `FLDMIAX/FSTMIAX`, and `FLDMDBX/FSTMDBX` use odd offsets, transfer D registers, and update `Rn` by `4 + 8 * nRegs` for IA/DB forms.
- `FLDMD/FSTMD`, `FLDMIAD/FSTMIAD`, and `FLDMDBD/FSTMDBD` use even offsets and update `Rn` by `8 * nRegs`.

Both families reject invalid writeback through r15, reject Thumb use of r15 as base, enforce nonzero register counts, reject D register ranges beyond D31, and side-exit on false conditions before memory operations. Base update ordering mirrors the stack-extension reasoning used elsewhere: decrementing writeback occurs before transfers, incrementing writeback after transfers. Loads/stores use F64 D-register accessors.

The chunk ends in the `fmrx/fmxr` recognition block. The visible successful `FMRX` case transfers FPSCR to an integer register, or when `rD == 15`, copies FPSCR[31:28] into the integer condition flag thunk via `setFlags_D1(ARMG_CC_OP_COPY, ...)` and prints `fmstat`. The actual `FMXR` handling and later VFP cases are outside this chunk.

## Control Flow and State Model

Most decoders use a uniform boolean-recognizer contract: return `True` after emitting IR for a recognized instruction; return `False` when the encoding does not belong to the function. For dense decoders, local labels such as `after_vfp_fldmx_fstmx` and `after_vfp_fldmd_fstmd` avoid treating rejected subforms as global failures.

Instruction conditionalization has three styles:

- Simple register/flag operations pass `condT` to conditional put helpers.
- Memory operations that could fault often emit a side exit (`mk_skip_over_T32_if_cond_is_false` or `mk_skip_over_A32_if_cond_is_false`) and then generate unconditional memory IR.
- Some ARMv8 acquire/release operations use guarded loads/stores but unconditional fences, a documented performance/correctness tradeoff.

Architectural state touched in this chunk includes integer registers, D/Q/F floating/vector registers, FPSCR, CC thunk fields, Q flag, GE flags, ITSTATE-derived SIGILL checks, memory effects, memory barriers, and load-linked/store-conditional reservation state.

## Dependencies

This chunk relies on earlier file helpers for IR construction and architectural access: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `unop`, `binop`, `triop`, `loadLE`, `storeLE`, `storeGuardedLE`, `loadGuardedLE`, `getIRegA/T`, `putIRegA/T`, `llGetIReg`, `llPutIReg`, `getDReg`, `putDReg`, `getDRegI64`, `putDRegI64`, `getQReg`, `putQReg`, `llGetFReg`, `llPutFReg`, `llGetFReg_up_to_64`, `llPutFReg_up_to_64`, `mk_get_IR_rounding_mode`, `align4if`, `mk_armg_calculate_condition`, and `nCC`.

It also depends on VEX IR operations and statements, ARM helper functions for saturation and flags, dirty helper functions for AES/SHA/PMULL, bit macros such as `BITSn` and `SLICE_UInt`, debug macro `DIP`, and side-exit/SIGILL helpers for ARM/Thumb conditional execution and IT block legality.

## Risks and Edge Cases

- The chunk starts inside `dis_neon_data_2reg_misc`, so variables and outer switch context are defined before line 7298.
- NEON and ARMv8 vector memory/layout code assumes little-endian ordering in several places. Porting or reusing this logic for big-endian guest state would be risky.
- Half/single NEON `VCVT` contains an unconditional assertion, so code beneath it is currently dead unless that assertion is removed.
- Many decoders manually duplicate ARM and Thumb bit-pattern recognition. Small encoding mistakes can create silent false negatives or wrong instruction selection.
- Several floating-point rounding implementations intentionally approximate architectural behavior, especially nearest-away/nearest-even and inexact signaling.
- Dirty helper calls depend on exact argument ordering after `breakupV128to32s`; any mismatch with helper ABI would produce wrong crypto/SHA results.
- Conditional memory handling is intentionally mixed between guarded memory operations and side exits. Fence conditionalization is documented as over-conservative in one ARMv8 path.
- The v6 media decoder is a long fall-through chain with many near-identical blocks, making copy/paste errors in opcode masks, register exclusions, Q/GE flag updates, or disassembly strings plausible.
- VFP multiple-transfer comments still include FIXME notes about alignment constraints.

## Unresolved Cross-Chunk References

- The opening NEON context, including the start of `dis_neon_data_2reg_misc` and definitions of `B`, `Q`, `F`, `size`, `dreg`, and `mreg`, is in the previous chunk.
- Delegated NEON decoders called by `dis_neon_data_processing` are outside this chunk unless their definitions appeared earlier.
- Main ARM/Thumb top-level decoders that call `decode_NEON_instruction_ARMv7_and_below`, `decode_V6MEDIA_instruction`, `decode_V8_instruction`, `mk_ldm_stm`, and `decode_CP10_CP11_instruction` are outside this chunk.
- The remainder of `decode_CP10_CP11_instruction` after line 14599 is unresolved, including `FMXR`, scalar VFP arithmetic/conversion, single-precision cases, and the `decode_success_vfp`/failure exits.
- Helper implementations for saturation, overflow detection, GE/Q flag manipulation, conditional side exits, SIGILL generation, and crypto/SHA dirty helpers are referenced but not defined in this chunk.


### chunk_738789544937_0003 lines 14600-21389

# Chunk Research: chunk_738789544937_0003

Source path: `sources/valgrind/VEX/priv/guest_arm_toIR.c`  
Line range: 14600-21389

## Scope

This chunk starts in the CP10/CP11 VFP decoder, immediately after FPSCR transfer handling, and continues through the end of `decode_CP10_CP11_instruction`, all of `decode_NV_instruction_ARMv7_and_below`, the full ARM-mode worker `disInstr_ARM_WRK`, and the beginning of `disInstr_THUMB_WRK` through early Thumb-2 register-shifted logical/test decoding. The range ends mid-decode of Thumb-2 `TST.W`/`TEQ.W Rn, Rm, {shift}`.

## APIs And Entry Points

- `decode_CP10_CP11_instruction(...)` is already open at the chunk start and ends in this range. It returns `True` only through `decode_success_vfp` after asserting the accepted instruction is CP10/CP11 space (`INSN(11,9) == 101`); otherwise it returns `False`.
- `decode_NV_instruction_ARMv7_and_below(DisResult* dres, const VexArchInfo* archinfo, UInt insn)` handles ARM `cond=NV` encodings for ARMv7-and-below: preload hints, ARM-to-Thumb `BLX`, barrier encodings, `CLREX`, and ARM-mode NEON dispatch.
- `disInstr_ARM_WRK(const UChar* guest_instr, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, Bool sigill_diag)` is the main ARM instruction translator. It sets `DisResult` defaults, reads the 32-bit instruction, establishes `condT`, emits IR, and centralizes decode success/failure finalization.
- `disInstr_THUMB_WRK(...)` begins in this chunk. It reads the first Thumb halfword, runs special-instruction recognition, performs IT-state analysis and preamble generation, decodes Thumb-16 instructions, then starts Thumb-32 decoding after fetching `insn1`.
- Local bit extraction macros are scoped per decoder (`INSN`, `INSN_COND`, `INSN0`, later `INSN1`) and are undefined after use where the whole function ends inside this chunk.

## VFP Decoder Coverage

The visible VFP portion handles register moves, VFP scalar/vector moves, floating-point constants, scalar loads/stores, arithmetic, compares, unary operations, conversions, and fixed-point conversion subsets.

- VMOV forms move between ARM integer registers and D/S registers, including paired GPR-to-D, D-to-paired-GPR, paired GPR-to-consecutive-S, consecutive-S-to-paired-GPR, scalar element inserts/extracts for 8/16/32-bit lanes, and immediate `VMOV.F32`/`VMOV.F64` constant materialization.
- `VDUP` duplicates a core register into D or Q vectors using lane-size-specific IR ops (`Iop_Dup32x4`, `Iop_Dup16x8`, `Iop_Dup8x16`, and D-register variants), rejecting invalid size and odd Q destination.
- Double-precision `FLDD`/`FSTD` and single-precision `FLDS`/`FSTS` compute an aligned base plus signed immediate offset, force conditional memory operations into an explicit skip path, then perform little-endian load/store.
- Double and single arithmetic switch on encoded opcode bits for multiply-accumulate, negative multiply-accumulate, multiply, add, subtract, divide, and VFPv4-style fused multiply-add/subtract spellings. These use ordinary multiply plus add IR and contain `XXXROUNDINGFIXME` notes for fused rounding behavior.
- Floating compares convert `Iop_CmpF64` results through `mk_convert_IRCmpF64Result_to_NZCV`, then update FPSCR bits 31:28. Single compares widen operands to F64 before comparison.
- Unary copy/abs/neg/sqrt are emitted for both F64 and F32, using fake or current rounding mode where required.
- Integer/floating conversions include signed/unsigned int-to-F64, F64-to-int with FPSCR or zero rounding, signed/unsigned int-to-F32 via F64, F32-to-int via F64, F32-to-F64, and F64-to-F32.
- Fixed-point `VCVT` supports selected 32-bit fixed/floating cases with `frac_bits` in 1..32, using F64 scaling by `2^frac_bits` and either nearest or zero rounding according to direction.

## ARM NV-Space Decoder

`decode_NV_instruction_ARMv7_and_below` is only called for `INSN_COND == 0xF`. It decodes:

- `PLD`/`PLDW` immediate and shifted-register forms, computing a temporary effective address only as a sanity/debugging aid for register form.
- `PLI` immediate form.
- ARM `BLX` immediate: updates LR to `pc+4`, sets R15 to a Thumb-tagged destination, marks `Dis_StopHere` and `Ijk_Call`.
- Barrier instructions (`ISB`, many `DSB` and `DMB` variants) into `IRStmt_MBE(Imbe_Fence)`.
- `CLREX` into `IRStmt_MBE(Imbe_CancelReservation)`.
- NEON ARM-mode dispatch through `decode_NEON_instruction_ARMv7_and_below` when `VEX_HWCAPS_ARM_NEON` is set.

Unrecognized NV-space encodings return `False` without finalizing `DisResult`.

## ARM Worker Control Flow

`disInstr_ARM_WRK` performs a strict top-down decode:

- Initializes `dres`, `r15written`, `r15guard`, and `r15kind`, reads `insn`, and asserts ARM alignment.
- Recognizes Valgrind "Special" ARM preambles for client request, guest_NRADDR, no-redirection branch-and-link, and IR injection.
- Computes `condT` for normal ARM condition codes. `AL` uses `IRTemp_INVALID` as unconditional; other conditions use `mk_armg_calculate_condition`.
- For `ARMCondNV`, it first calls the NV decoder and, if that fails, falls through to later ARMv8 decode via `after_v7_decoder`.
- Decoders either emit guarded straight-line IR, convert conditional trapping operations into skip-over side exits, or terminate the block by setting R15 and `dres.whatNext`.
- All successful paths jump to `decode_success`; failures jump to `decode_failure`.

`decode_success` finalizes ARM state. If an instruction wrote R15 through `putIRegA`, it turns that implicit write into a block-ending jump, adding a fallthrough exit first if the R15 write was conditional. Otherwise, it advances R15 by `dres.len` for continuing instructions. `decode_failure` emits diagnostics when requested, restores R15 to the current instruction, returns `Ijk_NoDecode`, and sets `dres.len = 0`.

## ARM Instruction Families In This Chunk

- ARMv5 data processing covers ADD/SUB/RSB/AND/ORR/EOR/BIC/MOV/MVN/CMP/CMN/TST/TEQ/ADC/SBC/RSC with shifter operands from `mk_shifter_operand`; flag updates use `setFlags_D1_D2`, `setFlags_D1_D2_ND`, and old C/V helpers.
- Load/store word and unsigned byte handle immediate and shifted-register addressing, pre/post/writeback summaries, guarded loads/stores, and return-kind recognition for stack-based PC loads.
- Load/store signed byte and halfword handle immediate/register addressing, invalid overlap checks, conditional branch-through-PC handling, guarded loads/stores, and writeback.
- Load/store multiple (`LDM/STM IA/IB/DA/DB`) delegates to `mk_ldm_stm` after rejecting empty/invalid reglists and forcing conditional memory sequences into skip-over side exits.
- Control flow includes immediate `B/BL`, register `BX/BLX` interworking, `CLZ`, multiply and long multiply families, integer divide, MLA/MLS, SMLAL/UMLAL, UMAAL, MSR/MRS/APSR manipulation, SVC, SWP/SWPB, exclusives, MOVW/MOVT, extend/rotate, BFI/BFC, UBFX/SBFX, doubleword load/store, REV/REV16/REVSH/RBIT, SMMUL, SMMLA, unprivileged loads/stores, CP15 thread/perf-register reads/writes, barriers, hints, VFP dispatch, V6 media dispatch, and ARMv8 fallback.
- Exclusive and SWP operations use `IRStmt_LLSC(Iend_LE, ...)`, with explicit comments noting little-endian guest assumptions.

## Thumb Worker Coverage

The beginning of `disInstr_THUMB_WRK` is included through line 21389:

- Initializes Thumb `dres` for 2-byte instructions, reads only `insn0` first, and defers `insn1` fetch until Thumb-32 decode is necessary.
- Recognizes Thumb "Special" preambles for the same Valgrind pseudo-instruction purposes as ARM.
- Runs backward IT-instruction analysis over up to nine prior halfwords in the same page to determine whether ITSTATE can be forced to zero. This is an optimization and is intentionally conservative.
- Builds Thumb conditional execution state: `old_itstate`, `new_itstate`, `condT`, and `cond_AND_notInIT_T`. The fallback preamble computes dynamic IT conditions and makes the AL case defined for Memcheck.
- Thumb-16 decoding includes arithmetic/logical low-register ops, shifts, extends, byte-reversal, SP-relative adds/subs, `BX`, `BLX`, `SVC`, high-register ADD/CMP/MOV, IT, CBZ/CBNZ, PUSH/POP, ALU immediate/register forms, many low-register load/store forms, PC/SP-relative loads, LDMIA/STMIA, unconditional and conditional branches, NOP/YIELD/WFE/SEV.
- Thumb-32 decoding begins by fetching `insn1`, setting `dres.len = 4`, then handles `BL`/`BLX` immediate, Thumb-2 load/store multiple, immediate ADD/ADDW/CMP/CMN/TST/TEQ/SUB/RSB/SUBW/ADC/SBC/ORR/AND/BIC/EOR/ORN, shifted-register ADD/SUB/RSB/ADC/SBC/logical operations, register-controlled shifts, and MOV/MVN with shift. The chunk ends while recognizing `TST.W`/`TEQ.W Rn, Rm, {shift}`.

## State And Side Effects

- Guest integer state is accessed via `getIRegA/T`, `putIRegA/T`, and `llPutIReg` for raw PC writes. Thumb PC values use bit 0 to encode CPSR.T in `OFFB_R15T`.
- Floating state is accessed through `getDReg`, `putDReg`, `getDRegI64`, `putDRegI64`, `getFReg`, `putFReg`, `getQReg`/`putQReg`, and `putMiscReg32` for FPSCR/thread registers.
- Condition-code state is represented as lazy ARM flag thunks. The chunk updates flags through `setFlags_*`, reads old C/V via helper calls, synthesizes/desynthesizes APSR, and writes FPSCR NZCV after VFP compares.
- Memory effects use `loadLE`, `storeLE`, `loadGuardedLE`, `storeGuardedLE`, and `IRStmt_LLSC`; trapping memory sequences often back out or postpone ITSTATE updates and use skip-over exits for conditional execution.
- `DisResult` controls block continuation, block termination, jump kind, instruction length, and hints. `Ijk_Call`, `Ijk_Ret`, `Ijk_Boring`, `Ijk_Sys_syscall`, `Ijk_Yield`, `Ijk_NoDecode`, `Ijk_NoRedir`, `Ijk_ClientReq`, and `Ijk_InvalICache` are visible in this chunk.

## Dependencies

This chunk depends heavily on helpers defined earlier or later in the file:

- IR construction helpers: `mkU32`, `mkU64`, `mkU8`, `mkexpr`, `unop`, `binop`, `triop`, `assign`, `stmt`, `newTemp`.
- Register helpers and offsets: `getIRegA/T`, `putIRegA/T`, `llGetIReg`, `llPutIReg`, VFP register helpers, `OFFB_FPSCR`, `OFFB_TPIDRURO`, `OFFB_TPIDRURW`, `OFFB_R15T`, `OFFB_NRADDR`, `OFFB_CMSTART`, `OFFB_CMLEN`.
- Flag/condition helpers: `mk_armg_calculate_condition`, `mk_armg_calculate_condition_dyn`, `mk_armg_calculate_flag_c`, `mk_armg_calculate_flag_v`, `mk_convert_IRCmpF64Result_to_NZCV`, `setFlags_D1_D2`, `setFlags_D1_D2_ND`, `setFlags_D1_ND`, `setFlags_D1`, `synthesise_APSR`, `desynthesise_APSR`.
- Addressing, shifts, and bit helpers: `mk_EA_reg_plusminus_*`, `mk_shifter_operand`, `compute_result_and_C_after_*`, `thumbExpandImm_from_I0_I1`, `ROR32`, `popcount32`, `isBadRegT`, `align4if`.
- Cross-decoder helpers: `mk_ldm_stm`, `decode_NEON_instruction_ARMv7_and_below`, `decode_V6MEDIA_instruction`, `decode_V8_instruction`, `decode_CP10_CP11_instruction`, `gen_SIGILL_T_if_*`, `mk_skip_over_A32/T16/T32_if_cond_is_false`, `compute_ITSTATE`, `it_length_table`.

## Risks And Edge Cases

- The chunk contains several documented precision/semantic gaps: fake rounding mode for many VFP operations, `XXXROUNDINGFIXME` for fused multiply-add/subtract, and VFP compare comments that ignore the `N` NaN-exception distinction.
- Multiple memory paths explicitly say alignment constraints are not handled or are ignored, especially ARM word/halfword/doubleword and VFP loads/stores.
- Conditional trapping operations are delicate: many paths must convert guards into skip-over exits and sometimes back out ITSTATE before memory access. Missing one of these would cause incorrect exception or IT-block behavior.
- R15/PC writes are intentionally centralized for ARM but manual in Thumb. Invalid combinations are usually rejected as undecodable; an omitted overlap check could produce competing PC or base-register updates.
- LL/SC and SWP/exclusive translations assume little-endian guest ordering.
- Some architectural behavior is approximated: CP15 PMUSRENR reads return zero, all barrier variants become generic `Imbe_Fence`, SEV is treated as a no-op, and prefetch hints generally only print/discard.
- Thumb IT backward analysis is conservative and may lose optimization opportunities around branch targets after short IT blocks; the comments describe this as a known performance issue, not a correctness issue.

## Unresolved Cross-Chunk References

- The chunk starts after preceding VFP FPSCR `FMRX`/`FMXR` setup and within an already-open `decode_CP10_CP11_instruction`; full parameter setup, initial VFP decode cases, and macro definitions are in the previous chunk.
- `decode_CP10_CP11_instruction` calls and VFP/NEON/V6/V8 decoders depend on helper bodies outside this chunk for complete semantics.
- The chunk ends inside the Thumb-2 `TST.W`/`TEQ.W Rn, Rm, {shift}` block. The body of that decoder case, later Thumb-2 load/store/control/system instruction handling, Thumb-mode VFP/NEON/V6/V8 fallback, and Thumb success/failure finalization are in the next chunk.
- `disInstr_ARM` wrapper and later vector helper functions are outside this chunk; this report only covers the worker implementations visible here.


### chunk_8c6adb3b176e_0004 lines 21390-23891

# Chunk Research: chunk_8c6adb3b176e_0004

Source path: `sources/valgrind/VEX/priv/guest_arm_toIR.c`  
Line range: 21390-23891

## Scope

This chunk covers the final large body of `disInstr_THUMB_WRK`, including late Thumb-2 data-processing, load/store, branch, exclusive-access, barrier, preload, coprocessor, VFP/NEON/media/v8 fallback decoders, decode success/failure exits, the static IT-length helper table, and the exported top-level `disInstr_ARM` dispatcher. The last part of the chunk is disabled reference/test code in comments.

## APIs And Entry Points

- `disInstr_THUMB_WRK` continues from a previous chunk and ends here. This chunk does not introduce the function signature, but it owns many final decode cases and the `decode_failure` / `decode_success` labels.
- `disInstr_ARM(...)` is the externally visible top-level disassembler entry point for ARM guests. It receives an `IRSB`, guest code pointer, encoded delta/IP, architecture metadata, endianness, and SIGILL diagnostic flag, initializes file-scope decoder globals, then delegates to `disInstr_THUMB_WRK` or `disInstr_ARM_WRK` based on the low bit of `guest_IP_ENCODED`.
- `it_length_table[256]` is a static helper table for determining how many instructions an IT instruction conditionalizes. The table itself is not used within this chunk, but is likely consumed by earlier/later-local IT-state analysis in the same file.

## Decoded Instruction Families

- Logical/test and compare shifted-register Thumb-2 forms: TST/TEQ with `compute_result_and_C_after_shift_by_imm5` and `setFlags_D1_D2_ND`; CMP/CMN with shifted operand and `setFlags_D1_D2`.
- Immediate move forms: `MOV{S}.W`, `MVN{S}.W`, `MOVW`, and `MOVT`. `MOV{S}/MVN{S}` use `thumbExpandImm_from_I0_I1`, optionally preserve/recompute carry and overflow flags, and write with `putIRegT`. `MOVT` preserves the low halfword and replaces the upper halfword.
- Single-register loads/stores: offset/pre/post indexed `reg +/- #imm8`, register offset `reg + (reg << imm2)`, and immediate/literal `imm12` forms for byte, halfword, word, signed byte, and signed halfword variants. These paths select `IRType`, `IRLoadGOp`, guarded memory helpers, PC-load branch handling, and writeback rules.
- Doubleword loads/stores: `LDRD`/`STRD` indexed forms with `imm8 << 2` addressing and two 32-bit transfers. A special store-writeback-before-transfer path handles common stack-adjusting SP stores to avoid Memcheck/dynamic-stack false positives.
- Control-flow instructions: conditional `Bcond.W`, unconditional/IT-conditional `B.W`, and table branches `TBB`/`TBH`. These compute signed offsets, enforce IT-block placement, update PC with Thumb bit set, and stop the current IRSB when control transfers.
- Bitfield, extend, byte-swap, and count instructions: `UBFX`, `SBFX`, `UXTB`, `UXTH`, `SXTB`, `SXTH`, `UXTB16`, `SXTB16`, `BFI`, `BFC`, `UXTAH`, `SXTAH`, `UXTAB`, `SXTAB`, `CLZ`, `RBIT`, `REV`, `REV16`, and `REVSH`.
- Multiply/divide and long multiply-accumulate instructions: `MUL.W`, `SDIV.W`, `UDIV.W`, `UMULL`, `SMULL`, `MLA`, `MLS`, `UMLAL`, `SMLAL`, `UMAAL`, `SMMUL{R}`, and `SMMLA{R}`. These emit VEX integer multiply/divide and 64-bit combine/split operations.
- ADR variants: PC-relative add and subtract forms using `align4(PC)` and immediate extraction from split Thumb fields.
- APSR/system register moves: `MSR apsr, reg` via `desynthesise_APSR`, and `MRS reg, apsr` via `synthesise_APSR`.
- Exclusive loads/stores: `LDREX`, `LDREXB`, `LDREXH`, `LDREXD`, `STREX`, `STREXB`, `STREXH`, and `STREXD` using `IRStmt_LLSC`. Store-exclusive results are inverted to ARM convention: destination register gets 0 on success and 1 on failure.
- Barriers and reservation cancellation: `DSB`, `DMB`, `ISB` map to `IRStmt_MBE(Imbe_Fence)`, and `CLREX` maps to `IRStmt_MBE(Imbe_CancelReservation)`.
- Hints/preloads: `PLD`, `PLDW`, `PLI`, and `NOP` generally only disassemble and do not emit meaningful memory effects.
- CP15 thread/performance registers: Thumb encodings for `TPIDRURO`, `TPIDRURW`, and `PMUSRENR` read/write VEX guest offsets or return zero for user performance-monitor enable.
- Fallback decoders: VFP CP10/CP11, NEON when `VEX_HWCAPS_ARM_NEON` is set, v6 media, and v8-specific Thumb decode when the architecture level is at least 8.

## Control Flow

The chunk is a long ordered decode cascade. Each instruction family tests `insn0`/`insn1` bitfields with `INSN0`, `INSN1`, `BITS*`, and exact masks. A valid match emits IR, prints disassembly through `DIP`, and jumps to `decode_success`; invalid or unpredictable encodings usually fall through to later decoders, eventually reaching `decode_failure`.

Conditional execution is represented by `condT`. Most normal register/memory writes pass `condT` into `putIRegT`, `storeGuardedLE`, or `loadGuardedLE`. Some guarded loads write back unconditionally after the load because the old register value was supplied as the guarded-load fallback. Branching and exclusive-access instructions first call `mk_skip_over_T32_if_cond_is_false(condT)` and then use unguarded updates because the emitted skip has already handled the failed condition path.

PC-writing loads and branches terminate the block. For load-to-PC forms, the code enforces "not in IT block except last instruction" with `gen_SIGILL_T_if_in_but_NLI_ITBlock`, emits a conditional skip if necessary, sets `condT = IRTemp_INVALID`, writes PC through `llPutIReg(15, ...)`, and sets `dres.whatNext = Dis_StopHere` plus `dres.jk_StopHere = Ijk_Boring`. Conditional branch `Bcond.W` uses an `IRStmt_Exit` for the taken edge and writes the fall-through PC before stopping.

`decode_failure` optionally prints an unhandled Thumb instruction, restores `ITSTATE` to `old_itstate`, writes PC back to the current Thumb instruction address, sets `dres.len = 0`, and returns `Ijk_NoDecode`. `decode_success` asserts a legal decoded length, advances PC for `Dis_Continue`, leaves PC untouched for `Dis_StopHere`, emits a final newline, and returns the `DisResult`.

## State And Side Effects

- Register state is read with `getIRegT`/`llGetIReg` and written with `putIRegT`/`llPutIReg`. The public `disInstr_ARM` entry point sets global `irsb`, `host_endness`, `__curr_is_Thumb`, and `guest_R15_curr_instr_notENC`.
- Condition-code state is read and written through helpers such as `mk_armg_calculate_flag_c`, `mk_armg_calculate_flag_v`, `mk_armg_calculate_condition`, `setFlags_D1_D2`, `setFlags_D1_D2_ND`, `synthesise_APSR`, and `desynthesise_APSR`.
- Memory state is changed through `storeGuardedLE`, `loadGuardedLE`, `loadLE`, and `IRStmt_LLSC`. The chunk assumes little-endian semantics for these Thumb memory/exclusive encodings by using `Iend_LE` and little-endian helpers.
- IT state is explicitly restored on failure and temporarily restored around unprivileged memory accesses (`LDRT`, `STRT`, byte/halfword variants) by writing `old_itstate` before the memory operation and `new_itstate` afterward.
- Guest miscellaneous state includes `OFFB_TPIDRURO`, `OFFB_TPIDRURW`, `OFFB_R15T`, and barrier/reservation state represented by `IRStmt_MBE`.

## Dependencies

This chunk depends heavily on earlier definitions in the same source file: decoder globals, `INSN0`/`INSN1` macros, `DIP`/`DIS`, `DisResult dres`, `condT`, `old_itstate`, `new_itstate`, `guest_R15_curr_instr_notENC`, register helpers, IT-state helpers, disassembly buffers, and integer/flag helper routines. It also depends on VEX IR constructors and enums such as `IRTemp`, `IRExpr`, `IRStmt_Exit`, `IRStmt_LLSC`, `IRStmt_MBE`, `Iop_*`, `ILGop_*`, `Ity_*`, `Ijk_*`, and `Dis_*`.

Fallback decoding relies on sibling decoder functions `decode_CP10_CP11_instruction`, `decode_NEON_instruction_ARMv7_and_below`, `decode_V6MEDIA_instruction`, `decode_V8_instruction`, and `disInstr_ARM_WRK`. Hardware/architecture decisions come from `archinfo->hwcaps`, `VEX_HWCAPS_ARM_NEON`, and `VEX_ARM_ARCHLEVEL`.

## Risks And Edge Cases

- Several comments acknowledge intentional approximations or open concerns: barriers/preloads may be emitted unconditionally despite `condT`, and doubleword exclusive accesses have explicit `FIXME` comments about assuming little-endian guest layout.
- Division by zero behavior is delegated to VEX `Iop_DivS32`/`Iop_DivU32`; this chunk does not add explicit ARM architectural divide-by-zero handling.
- PC loads and branches are sensitive to IT-block legality and block termination. Missing or misplaced `mk_skip_over_T32_if_cond_is_false` / `condT = IRTemp_INVALID` would corrupt conditional branch semantics, so these patterns are high-risk when modifying nearby code.
- Some memory paths intentionally update SP/base before a store to satisfy Memcheck and stack-growth heuristics, even though comments note it can make a faulting instruction non-restartable.
- Register validity filtering is instruction-specific and easy to get wrong: many cases disallow PC/SP differently, allow PC only for literal loads or BFC aliases, and reject overlapping writeback registers.
- Preload and hint instructions mostly only print disassembly. If a future backend wants stronger cache/prefetch modeling, these no-op decode paths would be a semantic gap.

## Unresolved Cross-Chunk References

- The opening `TST/TEQ` block begins mid-condition at line 21390, so the exact full opcode predicate and preceding neighboring decoders are in the previous chunk.
- `disInstr_THUMB_WRK` setup, local variables, Thumb instruction fetch/decode prelude, IT-state computation, and macro definitions are outside this chunk.
- `it_length_table` is defined here but its consumers appear outside this chunk.
- `disInstr_ARM` delegates ARM-mode decoding to `disInstr_ARM_WRK`, whose implementation is outside this chunk.
- Helper implementations for register access, flag synthesis/desynthesis, guarded memory operations, condition skips, VFP/NEON/media/v8 decode, bit reversal/byte reversal, rotate, and Thumb immediate expansion are outside this chunk.
- Commented reference/test code at the end mentions VFP comparison conversion and SIMD interleave helpers handled elsewhere in the file; it is not active code in this chunk.


# Research: sources/valgrind/VEX/priv/guest_arm64_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ef3b354f1379_0001: lines 1-7315
- chunk_763bbada658f_0002: lines 7316-13857
- chunk_4aaea022fbab_0003: lines 13858-16582

## Synthesized Findings

### chunk_ef3b354f1379_0001 lines 1-7315

# Chunk Research: chunk_ef3b354f1379_0001

Source: `sources/valgrind/VEX/priv/guest_arm64_toIR.c`
Line range: 1-7315

## Scope

This chunk covers the opening 7315 lines of Valgrind/VEX's ARM64 guest-to-IR translator. It includes file-level limitations and special-instruction notes, global translation state, IR construction helpers, guest register accessors, condition-code/flag helpers, integer data-processing decoders, vector interleave/deinterleave math helpers, and most of the load/store decoder. The chunk ends inside the ARMv8.1 LSE compare-and-swap decoder, immediately after emitting the beginning of an `IRStmt_CAS`.

## APIs And Entry Points

- File-global translator state:
  - `host_endness` records host endianness for SIMD/FP lane offsets.
  - `guest_PC_curr_instr` records the address of the currently translated instruction.
  - `irsb` is the active `IRSB*` receiving generated VEX IR.
- Instruction bit helpers:
  - `getUIntLittleEndianly` fetches AArch64 instruction words from bytes.
  - `sx_to_64`, `BITS2` through `BITS12`, and `SLICE_UInt` implement sign extension and bitfield extraction.
- IR construction helpers:
  - Constant/read/temp helpers: `mkV128`, `mkU64`, `mkU32`, `mkU16`, `mkU8`, `mkU`, `mkexpr`, `newTemp`, `newTempV128`, and `newTempsV128_*`.
  - Expression/statement helpers: `unop`, `binop`, `triop`, `qop`, `loadLE`, `storeLE`, `stmt`, and `assign`.
  - Type-dispatched IROp selectors for integer, floating, vector arithmetic, vector compares, saturating/narrowing shifts, lane concatenation/interleave, and floating vector min/max/add.
- Guest state accessors:
  - Integer register helpers map AArch64 register numbers to `VexGuestARM64State` offsets and handle register 31 as either SP or zero register depending on context.
  - Q-register helpers read/write whole V128 registers, low lanes, high 64-bit halves, and arbitrary lanes using `host_endness == VexEndnessLE`.
  - `mk_get_IR_rounding_mode` extracts FPCR rounding bits and converts ARM encoding to VEX IR rounding mode encoding.
- Condition and flag APIs:
  - `nameARM64Condcode`/`nameCC` provide trace names.
  - `mk_arm64g_calculate_condition_dyn`, `mk_arm64g_calculate_condition`, `mk_arm64g_calculate_flag_c`, and `mk_arm64g_calculate_flags_nzcv` emit helper calls to `arm64g_*` condition/flag calculation functions.
  - `setFlags_D1_D2_ND`, `setFlags_ADD_SUB`, `setFlags_ADC_SBC`, `setFlags_ADD_SUB_conditionally`, `setFlags_LOGIC`, and `setFlags_COPY` maintain the lazy CC thunk fields.
- Decoder entry points in this chunk:
  - `dis_ARM64_data_processing_immediate` handles immediate arithmetic, PC-relative addressing, logical immediates, move-wide immediates, bitfield moves, and extracts.
  - `dis_ARM64_data_processing_register` handles shifted/extended register arithmetic, ADC/SBC, logical register ops, multiply/divide variants, conditional select/compare, shifts, bit/byte reversal, CLZ/CLS, CRC32, and related integer data-processing forms.
  - `dis_ARM64_load_store` handles many integer, SIMD/FP, structure, exclusive, acquire/release, prefetch, LSE atomic, and the beginning of CAS load/store encodings.

## Control Flow

- The helper layer is intentionally thin: most functions allocate temps, emit one or more `IRStmt`s into the global `irsb`, and return `IRExpr*` or `IRTemp` values for decoder routines to compose.
- Decoders follow a sequential pattern:
  - Define `INSN(hi, lo)` as a local bit-slice macro.
  - Test major opcode bit patterns in ARM encoding order.
  - Validate illegal combinations and fall through when not matched.
  - Build VEX IR for the instruction and return `True`.
  - On complete failure, optionally print a `sigill_diag` diagnostic and return `False`.
- `dis_ARM64_data_processing_immediate` flow:
  - ADD/SUB immediate computes an immediate shifted by 0 or 12, writes either SP/ZR form depending on flag setting, and updates flags for `ADDS/SUBS`.
  - ADR/ADRP computes PC-relative constants using `guest_PC_curr_instr`.
  - Logical immediates call `dbm_DecodeBitMasks`; `ANDS` additionally updates lazy flags.
  - MOVZ/MOVN/MOVK either replace the destination or merge a 16-bit lane into the old destination.
  - Bitfield instructions use `DecodeBitMasks`, special-case common ASR/LSR/LSL and sign-extension aliases, otherwise build the generic rotated/masked/extended form.
  - EXTR concatenates two registers conceptually by combining shifts from source-high and source-low.
- `dis_ARM64_data_processing_register` flow:
  - Uses `getShiftedIRegOrZR` for shifted second operands; callers reject illegal ROR where required.
  - Arithmetic and logic register ops share type-dispatched helpers and only update flags for flag-setting encodings.
  - ADC/SBC materialize the old carry with `mk_arm64g_calculate_flag_c`.
  - Conditional selects and conditional compares use `mk_arm64g_calculate_condition` and `IRExpr_ITE`.
  - CRC32 variants dispatch through arrays of helper function pointers/names and emit CCall IR.
- Vector structure load/store flow:
  - Full-width interleave/deinterleave helpers rearrange 1-4 vectors for ST1-ST4 and LD1-LD4 over 128-bit lanes.
  - Half-width wrappers duplicate lanes into V128, call the full-width helpers at the next lane size, then halve results with CatEven-style ops.
  - Multiple-structure loads/stores use those helpers around a sequence of contiguous memory transfers and then optionally update the base register.
- Load/store control flow:
  - `gen_indexed_EA` validates register-offset addressing encodings and returns `IRTemp_INVALID` on unhandled/invalid combinations.
  - Ordinary loads/stores compute transfer address temps, perform loads/stores with widening or narrowing helpers, and handle SP stack-alignment checks only as FIXME comments.
  - Pre/post-indexed and pair forms compute both transfer address and writeback address. Some stack stores with negative pre-index update SP before the memory access for Memcheck/stack-growth behavior.
  - Exclusive and LSE atomics check alignment with `gen_SIGBUS_if_not_XX_aligned`, optionally emit memory fences, and lower either to `IRStmt_LLSC` or a fallback state-machine/CAS sequence depending on `abiinfo->guest__use_fallback_LLSC`.
  - LSE arithmetic atomics emit load, operation, CAS, optional fences, and an exit back to `guest_PC_curr_instr` to retry when the CAS observed value differs.

## State And Data Model

- Guest architectural state is represented by `VexGuestARM64State` offsets:
  - General registers `guest_X0` through `guest_X30`, `guest_XSP`, `guest_PC`.
  - Lazy flags `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, `guest_CC_NDEP`.
  - FP/SIMD state `guest_Q0` through `guest_Q31`, `guest_FPCR`, `guest_QCFLAG`.
  - Atomic fallback state `guest_LLSC_SIZE`, `guest_LLSC_ADDR`, `guest_LLSC_DATA_LO64`, and `guest_LLSC_DATA_HI64`.
- Register 31 is context-sensitive:
  - `orSP` helpers map it to SP.
  - `orZR` helpers read zero and ignore writes.
  - This distinction is central to arithmetic, load/store addressing, and trace formatting.
- Integer 32-bit writes are modeled as zero-extending writes into the underlying 64-bit guest register.
- Q-register lane access is modeled by byte offsets into `VexGuestARM64State`; this chunk assumes little-endian host layout for lane offset calculations.
- Lazy condition-code state stores enough operands/opcode data for later helper calls rather than eagerly calculating NZCV for most arithmetic.
- Atomic fallback state models the guest LL/SC reservation in guest state. Load-linked stores size/address/data, and store-conditional clears size, checks reservation properties, performs CAS, and writes success/failure status.
- Memory accesses in this chunk are explicitly little-endian through `loadLE`, `storeLE`, `IRStmt_LLSC(Iend_LE, ...)`, and `IRStmt_CAS(... Iend_LE ...)`.

## Dependencies

- VEX headers and core APIs:
  - `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `libvex_guest_arm64.h`.
  - `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, and `guest_arm64_defs.h`.
- VEX IR constructors and utilities:
  - `IRExpr_*`, `IRStmt_*`, `IRConst_*`, `newIRTemp`, `addStmtToIRSB`, `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, `integerIRTypeOfSize`, `mkIRExprVec_*`, `mkIRExprCCall`, `mkIRCAS`.
- ARM64 guest helper functions declared elsewhere:
  - Condition/flag helpers: `arm64g_calculate_condition`, `arm64g_calculate_flag_c`, `arm64g_calculate_flags_nzcv`.
  - CRC helpers: `arm64g_calc_crc32b/h/w/x` and `arm64g_calc_crc32cb/ch/cw/cx`.
- ABI/config dependencies:
  - `VexAbiInfo` supplies `guest__use_fallback_LLSC`.
  - `DisResult` and `Dis_HintVerbose` are used by decoders to report success and verbose hints.
- Runtime effects:
  - `IRStmt_Exit` uses `Ijk_SigBUS` for misaligned atomic accesses and `Ijk_Boring` for retry/continuation control flow.
  - `IRStmt_MBE(Imbe_Fence)` models acquire/release barriers.
- Debug output uses global `vex_traceflags`, `VEX_TRACE_FE`, `vex_printf`, and `vex_sprintf` through `DIP`/`DIS`.

## Risks And Edge Cases

- The file-level comments list known correctness limitations for NaN-sensitive FP min/max comparisons, FMULX, multiply-add double rounding, FRINTX inexact flags, and FCVTXN round-to-odd. Those limitations are visible at the file start but most affected FP decoders are outside this chunk.
- The special Valgrind preamble instructions are documented here but decoded later outside this chunk; cross-chunk behavior must match the four documented post-preamble words.
- `setFlags_D1_D2_ND` has suspicious assertions written as `typeOfIRTemp(irsb->tyenv, t_dep1 == Ity_I64)` and similarly for other temps. As written, the equality expression is passed as the temp argument, so this deserves verification against the actual macro/API behavior.
- `offsetQRegLane` asserts `host_endness == VexEndnessLE`; non-little-endian hosts are not handled for SIMD/FP sub-register access in this chunk.
- Many decode paths use `vassert` for impossible or invalid internal cases, so malformed instructions that slip past validation can abort translation rather than return `False`.
- Stack-pointer alignment checks are repeatedly marked `FIXME generate stack alignment check` for load/store addressing through SP.
- Several disassembly strings appear inconsistent with AArch64 terminology in indexed addressing (`uxtx`/`sxtx` printed for 32-bit extended forms) and could be cosmetic trace issues.
- `gen_indexed_EA` intentionally rejects some "ATC" or unverified cases even if possibly architecturally valid.
- Pair loads/stores reject some writeback-overlap combinations and load-same-register pairs, but behavior for all ARM constrained-unpredictable cases is not fully documented here.
- Early SP writeback for negative stack stores is deliberate but subtle; wrong ordering would affect Memcheck stack checks and stack-extension behavior.
- Exclusive fallback lowering is complex and depends on scheduler code clearing `guest_LLSC_SIZE` when a thread is scheduled. That scheduler behavior is outside this chunk.
- Atomic LSE lowering retries by exiting to the current instruction address after CAS failure; correctness depends on the dispatcher re-executing the instruction and preserving the intended memory-barrier placement.
- LSE atomic acquire barrier is skipped when `tt == 31` in this implementation; confirm against ARM semantics for no-return-register forms.
- The chunk ends mid-CAS for LSE compare-and-swap, so final CAS result handling and register update semantics are not visible here.

## Unresolved Cross-Chunk References

- `dis_ARM64_load_store` continues after line 7315. The CAS decoder beginning at lines 7283-7315 is incomplete in this chunk; the emitted CAS statement, barriers, old-value writeback, tracing, and return/fallthrough logic must be confirmed in the next chunk.
- Top-level dispatch functions (`disInstr_ARM64_WRK` and `disInstr_ARM64`) are outside this chunk, so how these decoder blocks are ordered relative to branch/misc and SIMD/FP decoders is unresolved here.
- Branch, system, special Valgrind preamble, and IR injection decoding is outside the chunk even though the opening comments document special instructions.
- Most SIMD/FP arithmetic decoders are outside this chunk. This chunk provides many vector and FP helper APIs that are referenced later but does not show their main consumers.
- Helper functions from `guest_arm64_defs.h` and other VEX files provide condition-code calculations, CRC calculations, guest layout definitions, and ABI fields; this chunk only shows their calls.
- Scheduler cooperation for fallback LL/SC reservation clearing is referenced in comments but implemented outside this source range.
- Any final per-file summary and checklist state are intentionally outside this worker report.


### chunk_763bbada658f_0002 lines 7316-13857

# Chunk Research: chunk_763bbada658f_0002

Source path: `sources/valgrind/VEX/priv/guest_arm64_toIR.c`
Line range: 7316-13857

## Scope

This chunk covers a large middle slice of the ARM64-to-VEX IR translator. It begins inside the tail of `dis_ARM64_load_store`, at the final ARMv8.1 LSE compare-and-swap handling, then includes the complete `dis_ARM64_branch_etc` decoder for control-flow, system-register, cache-maintenance, barrier, hint, and exception-like instructions.

The remainder of the range introduces the SIMD/FP helper layer and many AdvSIMD decoder functions. The helper layer builds reusable IR for lane interleaving, immediate expansion, table lookup, widening, narrowing, pairwise/fold reductions, saturating arithmetic, QC flag updates, floating pairwise rearrangement, and fixed-point conversion scaling. The decoder layer begins with EXT/TBL/TBX/ZIP/UZP/TRN/copy/immediate/scalar forms and continues through vector shift, three-different, three-same, FP16, and the start of two-register-misc instructions. The range ends mid-function in `dis_AdvSIMD_two_reg_misc`, immediately after the `CMLT ... #0` case returns.

## APIs And Functions Defined

- `dis_ARM64_branch_etc(dres, insn, archinfo, abiinfo, sigill_diag)` decodes non-load/store ARM64 instructions including branches, sysreg moves, barriers, cache maintenance, hints, traps, and CLREX.
- Lane rearrangement constructors `mk_CatEvenLanes*`, `mk_CatOddLanes*`, and `mk_Interleave*` wrap VEX vector interleave/cat IROps for 64x2, 32x4, 16x8, and 8x16 lane shapes.
- Immediate helpers `Replicate`, `Replicate32x2`, `Replicate16x4`, `Replicate8x8`, `VFPExpandImm`, and `AdvSIMDExpandImm` implement ARM FP/SIMD immediate expansion contracts.
- Decode-shape helpers `getLaneInfo_Q_SZ`, `getLaneInfo_IMMH_IMMB`, `handle_DUP_VEC_ELEM`, `math_DUP_VEC_ELEM`, and `math_VEC_DUP_IMM` map instruction fields to lane counts, types, vector constants, and duplicated lane values.
- SIMD math helpers include `math_FOLDV`, `math_TBL_TBX`, `math_BINARY_WIDENING_V128`, `math_ABD`, `math_WIDEN_LO_OR_HI_LANES`, `math_WIDEN_EVEN_OR_ODD_LANES`, `math_NARROW_LANES`, `math_SQABS`, `math_SQNEG`, `math_MULL_ACC`, `math_SQDMULL_ACC`, `math_MULLS`, `math_SQDMULH`, `math_SQRDMLAH`, `math_QSHL_IMM`, `math_RHADD`, `math_ADDLP`, and `math_REARRANGE_FOR_FLOATING_PAIRWISE`.
- State helpers `putLO64andZUorPutHI64`, `math_ZERO_ALL_EXCEPT_LOWEST_LANE`, `updateQCFLAGwithDifferenceZHI`, and `updateQCFLAGwithDifference` encapsulate destination-register merging/zeroing and sticky saturation status updates.
- Fixed-point conversion scale helpers `two_to_the_minus` and `two_to_the_plus` recursively compute powers of two for SCVTF/UCVTF and FCVTZS/FCVTZU immediate forms.
- AdvSIMD decoder functions visible in this chunk include `dis_AdvSIMD_EXT`, `dis_AdvSIMD_TBL_TBX`, `dis_AdvSIMD_ZIP_UZP_TRN`, `dis_AdvSIMD_across_lanes`, `dis_AdvSIMD_copy`, `dis_AdvSIMD_modified_immediate`, `dis_AdvSIMD_scalar_copy`, `dis_AdvSIMD_scalar_pairwise`, `dis_AdvSIMD_scalar_shift_by_imm`, `dis_AdvSIMD_scalar_three_different`, `dis_AdvSIMD_scalar_three_same`, `dis_AdvSIMD_scalar_three_same_extra`, `dis_AdvSIMD_scalar_two_reg_misc`, `dis_AdvSIMD_scalar_two_reg_misc_fp16`, `dis_AdvSIMD_scalar_x_indexed_element`, `dis_AdvSIMD_shift_by_immediate`, `dis_AdvSIMD_three_different`, `dis_AdvSIMD_three_same`, `dis_AdvSIMD_three_same_extra`, `dis_AdvSIMD_three_same_fp16`, and the beginning of `dis_AdvSIMD_two_reg_misc`.

## Control Flow

`dis_ARM64_branch_etc` is a linear pattern-matching decoder. Each block tests bit fields with `INSN`, builds IR, sets `dres` when the instruction terminates the current IRSB, emits `DIP`, and returns `True`. If no case matches it optionally prints a SIGILL diagnostic and returns `False`.

Branch cases update PC and `DisResult` precisely:

- Conditional `B.cond`, `CBZ/CBNZ`, and `TBZ/TBNZ` emit `IRStmt_Exit` to the taken target, set the fall-through PC to `guest_PC_curr_instr + 4`, and stop with boring jump kind.
- Immediate and register branches set PC directly. `BL`/`BLR` also write link register X30 and use `Ijk_Call`; `RET` uses `Ijk_Ret`; plain `B` and `BR` use boring stop kinds.
- `SVC #0`, `BRK`, `YIELD`, cache-maintenance exits, and illegal DC ZVA each stop the block with special jump kinds such as syscall, trap, yield, instruction-cache invalidation, data-cache flush, or SIGILL.

System-register decoding is also linear. Recognized `MRS` and `MSR` forms either call dirty helpers, use faked constants, or read/write guest-state offsets such as `OFFB_TPIDR_EL0`, `OFFB_FPCR`, `OFFB_QCFLAG`, and flag thunks for NZCV. Cache maintenance uses `archinfo` line-size fields to align ranges and writes `OFFB_CMSTART`/`OFFB_CMLEN` before requesting frontend/backend cache actions.

The SIMD helpers generate IR expression trees rather than dispatching instructions directly. Many allocate temporaries, assign intermediate vector expressions, and return an `IRTemp` to decoder callers. Saturating helpers usually compute both saturated and unsaturated results so the caller can update `QCFLAG`.

The AdvSIMD decoder functions follow a common shape: validate the top-level encoding, extract fields, test sub-opcodes, reject architecturally invalid shapes with `return False`, generate VEX IR, write vector/scalar register state, print disassembly, and return `True`. There is no table-driven dispatch in this chunk; the master caller that orders these decoder functions is outside the range.

## State And Data Effects

- Integer state changes include general register writes via `putIReg*`, PC writes via `putPC`, and flag-state changes via `setFlags_COPY`.
- Vector/FP state changes use `putQReg128`, `putQRegLO`, `putQRegLane`, and `putLO64andZUorPutHI64`. Many 64-bit vector forms explicitly zero the upper half with `math_MAYBE_ZERO_HI64`, `Iop_ZeroHI64ofV128`, or lane writes.
- System state touched in this range includes `OFFB_TPIDR_EL0`, `OFFB_FPCR`, `OFFB_QCFLAG`, `OFFB_CMSTART`, `OFFB_CMLEN`, and LLSC reservation state through `OFFB_LLSC_SIZE` or `Imbe_CancelReservation`.
- Memory effects include LSE CAS/CASP IR statements at the beginning of the chunk and `DC ZVA` stores that zero a cache block-sized range. Cache maintenance instructions do not directly model data mutation except for DC ZVA; they request exits with invalidate/flush jump kinds.
- Memory-ordering effects are modeled with `IRStmt_MBE(Imbe_Fence)` for acquire/release LSE cases, barriers, cache maintenance, and conservative ordering around maintenance exits.
- Dirty helpers are used for host or environment-dependent values: MIDR_EL1, ID_AA64PFR0_EL1, ID_AA64ISAR0/1_EL1, ID_AA64MMFR0/1_EL1, CNTVCT_EL0, CNTFRQ_EL0, and 64-bit polynomial multiply (`arm64g_dirtyhelper_PMULLQ`).
- `QCFLAG` is sticky: helper update functions OR a detected saturated-vs-unsaturated difference into the existing V128 QC state rather than replacing it with a boolean scalar.

## Dependencies

- The chunk depends heavily on VEX IR constructors and statement builders: `newTemp`, `newTempV128`, `assign`, `stmt`, `mkexpr`, `mkU*`, `binop`, `unop`, `triop`, `IRStmt_Exit`, `IRStmt_CAS`, `IRStmt_Dirty`, `IRStmt_MBE`, and `unsafeIRDirty_1_N`.
- Register access, naming, and guest-state offsets are provided by surrounding file helpers outside this range: `getIReg*`, `putIReg*`, `getQReg*`, `putQReg*`, `nameIReg*`, `nameQReg*`, `nameArr_Q_SZ`, `math_MAYBE_ZERO_HI64`, `math_DUP_TO_V128`, `math_DUP_TO_64`, `mk_get_IR_rounding_mode`, and many `mkVec*` operator selectors.
- Branch behavior depends on globals and offsets defined elsewhere in the translator, especially `guest_PC_curr_instr` and `OFFB_PC`.
- Architecture and ABI inputs influence decoding: `VexArchInfo` supplies cache line sizes, DC ZVA prohibition, FP16 hwcaps, and cache block size; `VexAbiInfo` selects fallback LLSC handling for `CLREX`.
- Sysreg and PMULLQ behavior depends on helper symbols declared elsewhere: `arm64g_dirtyhelper_MRS_*`, `arm64g_dirtyhelper_PMULLQ`, and the VEX dirty-call ABI.
- FP16 decode functions are gated on `VEX_HWCAPS_ARM64_FP16`; without that hwcap they return `False` even if the bit pattern matches.

## Risks And Invariants

- This chunk is boundary-fragmented. Lines 7316-7387 are the end of `dis_ARM64_load_store`, and line 13857 is inside `dis_AdvSIMD_two_reg_misc`; standalone parsing of only this range is incomplete.
- Decoder ordering is an invariant controlled outside the chunk. Several bit patterns overlap at broad-mask level and rely on trying these functions in the correct surrounding order.
- Invalid instruction forms are commonly represented by `return False` rather than explicit SIGILL IR. The caller must distinguish unsupported/invalid cases and continue trying other decoders or raise SIGILL.
- Many helpers assert lane sizes and field ranges with `vassert`. If a caller passes an unchecked size or an invalid op selector, the translator can assert rather than gracefully reject the instruction.
- FP and SIMD approximations are explicitly noted in comments: FMAXNM/FMINNM are marked kludged, FMULX is treated as FMUL, FCVTXN uses nearest instead of round-to-odd, and FMLA/FMLS mention double rounding rather than fused operations.
- Saturating arithmetic correctness depends on comparing appropriately masked saturated and unsaturated results. Several scalar and Q=0 vector paths zero unused lanes to prevent non-participating lanes from polluting QC updates.
- Cache and sysreg emulation intentionally fakes or degrades architectural feature registers. This is a compatibility contract with Valgrind's emulation environment, not a complete reflection of host hardware.
- Immediate expansion helpers rely on exact ARM encoding details. `VFPExpandImm` contains a spec correction comment for exponent width, and `AdvSIMDExpandImm` has intentional overflow-before-widen behavior for some shifted immediates.
- `DC ZVA` computes the clear size from `archinfo->arm64_cache_block_size + 2`; the validity of that field is assumed from earlier architecture setup.
- The chunk contains many repeated zero-upper-lane patterns. Omitting one can leak stale high vector lanes into later instructions, especially in scalar or 64-bit vector forms.

## Unresolved Cross-Chunk References

- The beginning of `dis_ARM64_load_store`, including the full single-register CAS case that starts before line 7316, is outside this chunk.
- The rest of `dis_AdvSIMD_two_reg_misc` after line 13857 is outside this chunk, so the complete two-register-misc instruction surface and function epilogue are unresolved here.
- The top-level ARM64 dispatcher that calls `dis_ARM64_branch_etc` and the AdvSIMD decoder functions is outside this chunk; exact decoder precedence cannot be proven locally.
- Definitions of register accessor helpers, vector operator selector helpers, IR utility helpers, dirty helper declarations, guest-state offset constants, and `ARM64VecESize` enum values are outside this range.
- Some helper functions defined here are likely consumed by decoder functions later in the same source file but outside this chunk, especially generic SIMD widening/narrowing, QC update, table lookup, and pairwise rearrangement helpers.
- Correctness of faked system register values depends on comments and external kernel/emulation expectations not visible in this slice.


### chunk_4aaea022fbab_0003 lines 13858-16582

# Chunk Research: chunk_4aaea022fbab_0003

Source path: `sources/valgrind/VEX/priv/guest_arm64_toIR.c`
Line range: 13858-16582

## Scope

This chunk is the final slice of the ARM64 guest-to-VEX-IR translator. It starts in the middle of `dis_AdvSIMD_two_reg_misc`, continues through the complete fp16 AdvSIMD two-register misc decoder, vector-by-indexed-element and crypto/FP helper decoders, the SIMD/FP dispatcher, the single-instruction worker, and the public `disInstr_ARM64` entry point.

The code is executable decoder logic. It matches ARM64 instruction bitfields, emits VEX IR with helper constructors such as `assign`, `binop`, `triop`, `qop`, `stmt`, and `IRStmt_Dirty`, updates architectural guest state through register/flag/PC writers, and returns `True` only when an instruction encoding was accepted.

The requested range ends at the end of the file. The beginning is not a function boundary: lines before 13858 contain the earlier cases and prologue for `dis_AdvSIMD_two_reg_misc`.

## APIs And Functions Covered

- `dis_AdvSIMD_two_reg_misc` tail, beginning mid-function at line 13858: handles vector ABS/NEG, floating compare against zero, vector FABS/FNEG, narrowing and saturating narrowing, SHLL, vector FP narrow/long conversions, FRINT variants, vector FP-to-int conversions, reciprocal estimate, integer-to-FP vector conversion, floating reciprocal/rsqrt estimate, and vector FSQRT.
- `dis_AdvSIMD_two_reg_misc_fp16`: decodes fp16 vector FABS/FNEG, FSQRT, and FCMxx against zero when `VEX_HWCAPS_ARM64_FP16` is present.
- `dis_AdvSIMD_vector_x_indexed_elem`: decodes vector-by-element FMLA/FMLS, FMUL/FMULX, MLA/MLS/MUL, widening multiply-accumulate/subtract, saturating doubling multiply/accumulate/subtract, SQDMULH/SQRDMULH, and SQRDMLAH/SQRDMLSH.
- `dis_AdvSIMD_crypto_aes`, `dis_AdvSIMD_crypto_three_reg_sha`, `dis_AdvSIMD_crypto_two_reg_sha`, `dis_AdvSIMD_crypto_three_reg_sha512`, and `dis_AdvSIMD_crypto_two_reg_sha512`: decode AES, SHA1, SHA256, and SHA512 AdvSIMD crypto instructions, using dirty helpers for cryptographic transforms.
- `dis_AdvSIMD_fp_compare`, `dis_AdvSIMD_fp_conditional_compare`, and `dis_AdvSIMD_fp_conditional_select`: decode scalar FP compare, conditional compare, and conditional select instructions, including NZCV flag updates.
- `dis_AdvSIMD_fp_data_proc_1_source`, `dis_AdvSIMD_fp_data_proc_2_source`, and `dis_AdvSIMD_fp_data_proc_3_source`: decode scalar FP unary, binary, and fused ternary operations.
- `dis_AdvSIMD_fp_immediate`: decodes scalar `FMOV` immediate for S/D registers.
- `dis_AdvSIMD_fp_to_from_fixedp_conv` and `dis_AdvSIMD_fp_to_from_int_conv`: decode scalar FP/fixed-point/integer conversion and general-register FP move instructions.
- `dis_AdvSIMD_dot_product`: decodes vector and by-element `SDOT`/`UDOT`.
- `dis_ARM64_simd_and_fp`: dispatches the SIMD/FP top-level group to all specialized decoders in fixed order.
- `disInstr_ARM64_WRK`: initializes `DisResult`, fetches one 32-bit instruction, handles Valgrind special preambles, and dispatches top-level ARM64 instruction groups.
- `disInstr_ARM64`: public ARM64 instruction disassembler entry point; initializes translator globals, calls the worker, advances PC on success, and converts decode failures into `Ijk_NoDecode`.

## Control Flow

Most decoder functions have the same shape: define an `INSN` bit-slice macro, reject nonmatching fixed opcode fields, extract instruction fields into local `UInt`s, then test specific encodings with `if` or `switch` blocks. On a match, they emit IR, print a disassembly with `DIP`, return `True`, and stop. If no case matches, they return `False` and let the next decoder try the same instruction.

The tail of `dis_AdvSIMD_two_reg_misc` is mostly sequential pattern matching on `bitU`, `size`, and `opcode`. Several instruction families compute a small `ix` selector to normalize multiple encodings into one switch: FP comparisons against zero, FRINT, and FCVT vector conversions. Illegal lane arrangements such as non-Q 1D vector forms are rejected with `return False`.

`dis_AdvSIMD_vector_x_indexed_elem` additionally derives element indexes from `H`, `L`, and `M` bits. It rejects impossible byte/double indexed variants, duplicates the selected vector element with `math_DUP_VEC_ELEM`, and then emits vector operations over the duplicated lane.

Crypto decoders split vector registers into high/low 64-bit values and call dirty helpers via `unsafeIRDirty_1_N`. Several cases mask unused input halves before helper calls so Memcheck does not treat architecturally ignored bits as undefined-value uses.

Scalar FP compare/conditional compare convert VEX floating compare results to ARM64 NZCV with `mk_convert_IRCmpF64Result_to_NZCV`; conditional compare chooses between real compare flags and the immediate `nzcv` using `IRExpr_ITE` on `mk_arm64g_calculate_condition(cond)`.

`dis_ARM64_simd_and_fp` is a linear dispatcher. Earlier decoders shadow later ones if they accept an instruction, so decode order is part of the API. `disInstr_ARM64_WRK` is the top-level worker: it first recognizes Valgrind special 20-byte instruction sequences, then dispatches by `insn[28:25]` to data-processing, branch/system, load/store, register, or SIMD/FP decoders. `disInstr_ARM64` wraps this by setting globals and final PC/no-decode behavior.

## State And Data Effects

- Vector and FP register state is read through `getQReg128`, `getQRegLO`, `getQRegHI64`, and `getQRegLane`, and written through `putQReg128`, `putQRegLO`, `putQRegHI64`, `putQRegLane`, and `putLO64andZUorPutHI64`.
- Integer register state is read/written with `getIRegOrZR`, `getIReg32orZR`, `getIReg64orZR`, `putIRegOrZR`, `putIReg32orZR`, and `putIReg64orZR`.
- Narrow vector forms consistently zero or preserve upper halves according to AdvSIMD rules through `math_MAYBE_ZERO_HI64`, `math_MAYBE_ZERO_HI64_fromE`, `mkVecZEROHIxxOFV128`, and explicit `putQRegLane(dd, 1, mkU64(0))`.
- Saturating vector instructions update the FPSR QC flag through `updateQCFLAGwithDifference` or `updateQCFLAGwithDifferenceZHI` by comparing saturated and unsaturated results.
- FP rounding-sensitive operations depend on `mk_get_IR_rounding_mode()` or explicit `IRRoundingMode` constants such as `Irrm_ZERO`, `Irrm_PosINF`, `Irrm_NegINF`, `Irrm_NEAREST`, and `Irrm_NEAREST_TIE_AWAY_0`.
- Compare and conditional compare instructions update ARM64 flags via `setFlags_COPY`; normal FP/vector arithmetic does not alter flags.
- `disInstr_ARM64_WRK` and `disInstr_ARM64` update PC with `putPC`. Success with `Dis_Continue` advances by 4 or 20 bytes; special stop cases set `Ijk_ClientReq`, `Ijk_NoRedir`, or `Ijk_InvalICache`; failed decodes set PC back to the current instruction and return `Ijk_NoDecode`.
- `disInstr_ARM64` stores translation-wide globals: `irsb`, `host_endness`, and `guest_PC_curr_instr`.

## Dependencies

- VEX IR constructors and statement helpers: `newTemp`, `newTempV128`, `assign`, `mkexpr`, `unop`, `binop`, `triop`, `qop`, `mkU8`, `mkU32`, `mkU64`, `mkV128`, `stmt`, `IRStmt_Dirty`, and `unsafeIRDirty_1_N`.
- ARM64 register and flag helpers defined elsewhere in this file: Q/I register accessors, `putPC`, `setFlags_COPY`, `mk_arm64g_calculate_condition`, `nameQReg128`, `nameQRegLO`, `nameIRegOrZR`, `nameArr_Q_SZ`, and `nameCC`.
- Vector math helper layer: `mkVec*` opcode selectors, `math_MAYBE_ZERO_HI64`, `math_ADDLP`, `math_BINARY_WIDENING_V128`, `math_MULL_ACC`, `math_SQDMULL_ACC`, `math_SQDMULH`, `math_SQRDMLAH`, `math_WIDEN_LO_OR_HI_LANES`, lane concatenation helpers, and duplication helpers.
- IR floating/integer conversion and arithmetic primops such as `Iop_F32toF16`, `Iop_F64toF32`, `Iop_RoundF32toInt`, `Iop_F32toI32S`, `Iop_I64UtoF64`, `Iop_MAddF64`, `Iop_CmpF16`, and many vector comparison/arithmetic ops.
- Hardware capability data from `VexArchInfo`, especially `VEX_HWCAPS_ARM64_FP16` for fp16 scalar/vector decodes.
- Dirty helper functions for AES/SHA operations: `arm64g_dirtyhelper_AESE`, `AESD`, `AESMC`, `AESIMC`, `SHA1*`, `SHA256*`, and `SHA512*`.
- External Valgrind/VEX runtime concepts: `DisResult`, `Dis_Continue`, `Dis_StopHere`, `Ijk_*` jump kinds, `vex_inject_ir`, `OFFB_NRADDR`, `OFFB_CMSTART`, `OFFB_CMLEN`, `getUIntLittleEndianly`, and `vex_printf`.

## Risks And Invariants

- Decode order matters in `dis_ARM64_simd_and_fp`; moving a decoder can change which function claims overlapping encodings.
- Many cases return `False` for architecturally unallocated encodings. Treating those as assertions or silently accepting them would change SIGILL/no-decode behavior.
- The non-Q vector forms must zero the upper 64 bits. Several implementations rely on helper wrappers rather than explicit lane writes, so changing helper semantics has broad architectural impact.
- Saturating instructions depend on comparing the right saturated and nonsaturated intermediate values. Incorrect `opZHI` handling can set QC based on architecturally inactive high lanes.
- Several comments admit semantic approximations: `FCVTXN` uses `Irrm_NEAREST` though ARM says round-to-odd; vector/scalar `FRINTX` exact-exception behavior is uncertain or incomplete; scalar `FMAXNM`/`FMINNM` are mapped to non-NM max/min helpers; `FMULX` is treated like `FMUL`; vector FMLA/FMLS by element notes double rounding instead of fused FMA. These are known fidelity risks.
- FP compare functions intentionally ignore the exception distinction between signaling and quiet NaNs for `FCMP`/`FCMPE` and `FCCMP`/`FCCMPE`.
- Dirty crypto helpers are opaque side-effect boundaries from this chunk's perspective. Argument ordering and masking are critical for both correctness and undefined-value diagnostics.
- Special-instruction preamble handling reads five 32-bit words from `guest_instr`; callers must provide enough accessible bytes for the 20-byte special sequence probe.
- `disInstr_ARM64` assumes ARM64 fixed-width, 4-aligned instructions and asserts `guest_PC_curr_instr` alignment.
- Failed subdecoders are expected not to mutate `dres`; `disInstr_ARM64_WRK` asserts that invariant after a top-level decode failure.

## Unresolved Cross-Chunk References

- The prologue and earlier cases of `dis_AdvSIMD_two_reg_misc` are before line 13858. This chunk cannot independently describe all encodings accepted by that function.
- Helper implementations for register access, vector math construction, rounding mode extraction, QC flag update, NZCV conversion, condition evaluation, and naming are outside this range.
- Definitions and precise side effects of all `arm64g_dirtyhelper_*` crypto helpers are outside this chunk.
- Earlier SIMD/FP decoders called by `dis_ARM64_simd_and_fp` are outside this chunk; whole-group decode coverage and ordering effects require those earlier chunks.
- Non-SIMD top-level decoders called by `disInstr_ARM64_WRK` are outside this chunk: data-processing immediate, branch/system, load/store, and data-processing register.
- The file-level globals referenced here, including `irsb`, `host_endness`, and `guest_PC_curr_instr`, are defined earlier in the file.


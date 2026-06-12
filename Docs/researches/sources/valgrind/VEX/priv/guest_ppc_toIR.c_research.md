# Research: sources/valgrind/VEX/priv/guest_ppc_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_002fec4cc996_0001: lines 1-7199
- chunk_685ba9ba2ad9_0002: lines 7200-14412
- chunk_23f78324d4fd_0003: lines 14413-20923
- chunk_2034571e9dba_0004: lines 20924-27344
- chunk_5428d46bbf27_0005: lines 27345-33915
- chunk_1562d0e9ccfb_0006: lines 33916-38280

## Synthesized Findings

### chunk_002fec4cc996_0001 lines 1-7199

# Chunk Research: chunk_002fec4cc996_0001

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`
Line range: 1-7199

## Scope

This chunk is the opening slice of Valgrind VEX's PowerPC front end. It contains the file header, architecture notes, global translator state, guest-state offset macros, bitfield extractors, IR construction helpers, guest register accessors, condition-code and XER helpers, prefix-instruction helpers, several floating-point/vector/decimal support helpers, transactional-memory helpers, and the first integer instruction decoders.

The visible executable decoding logic begins at `dis_byte_reverse`, continues through integer multiply-add, prefixed `addi`, and most of `dis_int_arith`, then enters `dis_modulo_int`. The requested range ends mid-expression in the first modulo case at line 7199, so modulo translation is only partially visible.

## APIs And Helpers Defined

- File-wide translator state: `host_endness`, `guest_code`, `guest_CIA_bbstart`, `guest_CIA_curr_instr`, `irsb`, `mode64`, and `OV32_CA32_supported`. These are set by outer translation code later in the file and read throughout this chunk.
- Host ABI helper: `fnptr_to_fnentry()` normalizes C helper function pointers for ppc64 function-descriptor ABIs before creating VEX C calls or dirty helpers.
- Instruction-size and prefix constants: `WORD_INST_SIZE`, `PREFIX_INST_SIZE`, `PREFIX_INST`, `pType0` through `pType3`, `PREFIX_CHECK`, and `ISA_3_1_PREFIX_CHECK`.
- Debug-print macros: `DIP`, `pDIP`, `DIPp`, `DIPn`, and `DIS`, all gated by `vex_traceflags & VEX_TRACE_FE`.
- Guest-state offset macros: `OFFB_*` values map abstract guest fields to `VexGuestPPC32State` or `VexGuestPPC64State` offsets through `offsetofPPCGuestState`.
- Instruction field extractors: `ifieldOPC`, `ifieldOPClo*`, register extractors for GPR/VSX/prefix forms, immediate extractors, prefix type extraction, and sign-extension helpers.
- IR construction wrappers: `stmt`, `newTemp`, `assign`, `store`, `load`, `stmt_load`, `unop`, `binop`, `triop`, `qop`, `mkexpr`, `mkU*`, `mkV128`, boolean combinators, size-polymorphic operations, and narrowing/widening helpers.
- Vector packing/unpacking helpers: expansion of byte/halfword lanes, `breakV128to4x*`, `mkV128from*`, vector field extraction/insertion, odd-lane multiply macros, saturating narrow helpers, 128-bit comparisons, byte extraction from conceptual V256 pairs, and unsigned V128 compare for 32-bit mode.
- Guest register accessors: GPR, FPR/decimal FPR, vector, VSX, F128, CR fields, XER bits, FPSCR/C/FPCC, special registers via `PPC_GST`, syscall flag, and ACC accumulator rows.
- Status helpers: CR bit get/put, `set_CR0`, AltiVec/VSX CR6 compare summary, XER SO/OV/OV32/CA/CA32/BC accessors, arithmetic overflow/carry calculators, and SO/OV32 update helpers.
- Floating/vector support helpers: FP special-value classifiers for scalar and vector elements, denormal adjustment via VSCR[NJ], FPRF/C/FPCC storage through `generate_C_FPCC_helper`, SNaN-to-QNaN handling, NaN-sensitive negation, decimal/BCD validation and conversion helpers, BF16 conversion helpers, masked bit extraction/deposition helpers, and vector evaluate helpers.
- Dirty helper setup for advanced VSX/Matrix/PVC operations: `setup_fxstate_struct`, `vsx_matrix_ger`, `vsx_matrix_64bit_float_ger`, and `vector_gen_pvc_mask`.
- Transactional-memory helpers: `generate_TMreason` and `storeTMfailure`.
- Visible decoders: `dis_byte_reverse`, `dis_int_mult_add`, `dis_int_arith_prefix`, `dis_int_arith`, and the opening of `dis_modulo_int`.

## Control Flow

Most of the chunk is helper code used by later dispatcher logic. The typical flow is:

1. The outer decoder initializes the global state for the current instruction and basic block.
2. It calls one of the `dis_*` functions with a prefix word and suffix instruction word.
3. The decoder extracts fields, allocates IR temps, emits IR into `irsb`, writes guest-state offsets, and returns `True` on a recognized instruction or `False` to let dispatch try another decoder or fail.

`dis_byte_reverse` decodes ISA byte-reversal forms by secondary opcode and emits masks/shifts for halfword, word, or doubleword byte reversal. It writes the result to `rA`, intentionally using `rA` as destination and `rS` as source.

`dis_int_mult_add` handles `maddhd`, `maddhdu`, and `maddld`. It multiplies `rA` and `rB`, optionally adds `rC`, computes high/low pieces with 128-bit IR ops, and writes `rD`. These forms reject prefixed encodings via `PREFIX_CHECK`.

`dis_int_arith_prefix` handles prefixed and non-prefixed `addi`/`li` for opcode `0x0E`. For prefix type 2 in 64-bit mode it builds a 34-bit signed immediate from prefix and suffix fields, applies the prefix `R` bit as PC-relative addition to `guest_CIA_curr_instr`, and writes `rT`.

`dis_int_arith` handles immediate add/subtract/multiply forms and many XO-form arithmetic instructions. It computes the GPR result, updates XER CA/CA32 and OV/OV32/SO when the instruction requires it, and records CR0 when the Rc bit is set. It includes 32-bit and 64-bit variants of add, subtract, negate, multiply, divide, extended divide, and add-with-alternate-carry (`addex`).

`dis_modulo_int` starts at line 7146 and begins decoding `modud`; the visible range reaches calculation of a divide-by-zero mask but cuts off before the expression and function are complete.

## State And Data Effects

- IR is appended to the current `IRSB` through `stmt()` and `assign()`.
- Guest GPRs, FPRs, VSRs, CR fields, XER flags, FPSCR fragments, transaction registers, accumulator rows, and special state are represented as `IRStmt_Put`/`IRExpr_Get` at architecture-specific offsets.
- Loads, stores, and LLSC statements use `host_endness` to choose `Iend_BE` or `Iend_LE`.
- `mode64` selects I32 versus I64 guest register width and controls several helper paths where 32-bit mode lacks wide compare support.
- `OV32_CA32_supported` gates writes to ISA 3.0 XER `OV32` and `CA32`; unsupported writes are ignored.
- FPSCR is modeled only partially: rounding mode, decimal rounding mode, C, and FPCC are represented; exception-control writes can emit `EmWarn_PPCexns`.
- VSCR is masked to `MASK_VSCR_VALID`, and VSCR[NJ] controls vector denormal zeroing in `dnorm_adj_Vector`.
- Dirty helpers directly modify guest state for matrix GER and PVC-mask operations, with explicit `fxState` ranges declared for the affected ACC or VSR rows.
- Transactional-memory helper code writes TFIAR, TEXASR, TEXASRU, and TFHAR guest state.

## Dependencies

- Core VEX IR and guest-state APIs from `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `libvex_guest_ppc32.h`, `libvex_guest_ppc64.h`, `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, and `guest_ppc_defs.h`.
- `guest_ppc_defs.h` supplies PPC flag-operation enum values such as `PPCG_FLAG_OP_ADD`, helper prototypes such as `generate_C_FPCC_helper`, BCD conversion helpers, PVC dirty helpers, and matrix GER dirty helpers.
- The exact layout of `VexGuestPPC32State` and `VexGuestPPC64State` is required for every `offsetofPPCGuestState` use.
- The generated IR depends on many VEX `IROp` operators, including scalar arithmetic, 128-bit multiply/divide, vector lane ops, decimal ops, reinterpret ops, and compare ops.
- Correct helper-call behavior depends on `VexAbiInfo`, especially `host_ppc_calls_use_fndescrs` and `guest_stack_redzone_size`.
- Later dispatcher code outside this chunk decides ISA level (`allow_isa_3_0`, `allow_isa_3_1`), initializes `OV32_CA32_supported`, recognizes prefix words, and routes opcodes into these helper decoders.

## Risks And Invariants

- Global state must be initialized before any helper is used. `host_endness`, `mode64`, `guest_CIA_curr_instr`, and `irsb` are implicit inputs to most functions.
- Type discipline is critical. The helpers rely on VEX assertions that expressions have the expected IR type; mixing I32/I64 paths can produce invalid IR or wrong guest semantics.
- Endianness affects instruction fetch, memory operations, FPR offset mapping, and many later vector/VSX interpretations. The file's LE vector notes are part of the semantic contract.
- The CR representation is split across `guest_CRn_321` and `guest_CRn_0`; bit numbering follows IBM CR bit notation and is easy to invert.
- XER updates require exact distinction between CA, CA32, OV, OV32, and SO. Some instructions update only carry, some update overflow, and `addex` uses OV as an alternate carry source without updating SO in the CY=0 case.
- Division by zero and quotient-overflow cases intentionally do not raise exceptions. The IR operations and overflow helpers must preserve PPC's "undefined result but optional OV" behavior.
- Prefix handling is only valid in 64-bit mode and for specific prefix types. Prefix `R` changes effective-address/immediate semantics by adding the current instruction address.
- Dirty helpers must declare the right guest-state effects. Missing or wrong `fxState` metadata can break VEX optimization or register-state consistency.
- Several helper names contain comments indicating hardware limitations or modeling compromises, especially FPSCR exception handling, vector subnormal behavior, and unsupported or partially modeled FPSCR bits.
- This chunk is not syntactically complete for `dis_modulo_int`; line 7199 ends inside `assign(rD, binop(...`, so any local parser or review must include following lines.

## Unresolved Cross-Chunk References

- The outer decoder `disInstr_PPC_WRK` and public `disInstr_PPC` are far later in the file. They set the global state, compute ISA capability booleans, fetch prefix/suffix instruction words, and dispatch into the visible decoders.
- Most integer decoders after this chunk are outside the range: complete modulo, byte compare, misc integer, compare, logic, parity, rotate, load/store, branch, trap, system, memory sync, shift, and cache-management decoding.
- Floating-point, decimal floating-point, AltiVec, VSX, transactional-memory decoding, special-instruction handling, and final decode failure/success paths are outside this chunk.
- The first `dis_modulo_int` case continues at line 7200, and all subsequent modulo forms and final CR/writeback behavior are outside the requested range.
- Helper implementations called through C calls or dirty calls are declared in `guest_ppc_defs.h` but implemented elsewhere; this chunk only shows how their arguments and guest-state effects are wired.
- ISA capability variables such as `allow_isa_3_0` and `allow_isa_3_1` are referenced by macros or nearby later code but are not defined in this line range.


### chunk_685ba9ba2ad9_0002 lines 7200-14412

# Chunk Research: chunk_685ba9ba2ad9_0002

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 7200-14412

## Scope And Boundary

This chunk starts inside `dis_modulo_int` and ends inside `dis_fp_pair_prefix`. The visible code is a large middle section of the PowerPC-to-VEX IR translator covering integer modulo tail cases, byte/condition/integer compare logic, integer logical/rotate/shift/load/store families, branch/trap/syscall/memory/cache control, and the beginning of floating-point and VSX load/store/arithmetic helpers.

The code is organized as static decoder helpers that take `prefix` and `theInstr` fields, validate opcode/form constraints, emit `DIP`/`pDIP` disassembly text, construct VEX IR with `assign`, `putIReg`, `putFReg`, `putVSReg`, `putGST`, `store`, `load`, and return `True` on successful translation or `False` on invalid/unhandled encodings.

## APIs And Helper Surface

Visible decoder entry points and helper APIs:

- `dis_byte_cmp(prefix, theInstr)`: decodes `cmprb` and `cmpeqb`, updating CR fields with byte-range/equality results.
- `dis_int_misc(prefix, theInstr)`: currently handles `wait` as an immediate no-op from the translator perspective.
- `dis_int_cmp(prefix, theInstr)`: decodes signed/unsigned immediate/register compares and `setb`, writing CR fields or an integer result.
- `dis_int_logic(prefix, theInstr)`: handles immediate and X-form logical operations, sign/zero extension, count leading/trailing/popcount-like operations, `cmpb`, GPR/FPR moves, and `bpermd`.
- `dis_int_parity(prefix, theInstr)`: implements `prtyd` and `prtyw`.
- `dis_int_rot(prefix, theInstr)`: implements 32-bit and 64-bit rotate/mask/insert operations, including shifted mnemonic special cases.
- `dis_int_load_ds_form_prefix`, `dis_int_load_prefix`, `dis_int_load`: load decoders for prefixed and non-prefixed integer loads, including update forms and quadword loads.
- `dis_vector_splat_imm_prefix`, `dis_vector_permute_prefix`, `dis_vector_blend_prefix`: prefixed VSX 8RR:D/XX4 helpers for immediate splat, extended permute/evaluate, and variable blend.
- `dis_int_store_ds_prefix`, `dis_int_store_prefix`, `dis_int_store`: store decoders for prefixed and non-prefixed integer stores, including D/DS/X forms and quadword stores.
- `dis_int_ldst_mult`, `generate_lsw_sequence`, `generate_stsw_sequence`, `dis_int_ldst_str`: multiple and string load/store helpers, including early-exit sequences for byte counts.
- `branch_ctr_ok`, `branch_cond_ok`, `dis_branch`, `dis_pc_relative`: branch-condition helpers and branch/addpcis decoders.
- `dis_cond_logic`, `dis_set_bool_condition`: CR logical operations and CR-bit-to-GPR boolean materialization.
- `do_trap`, `dis_trapi`, `dis_trap`: trap condition construction and immediate/register trap decoders.
- `dis_syslink`: `sc`/`scv` handling and syscall stop setup.
- `dis_memsync`: barriers, load-reserve/store-conditional operations, and reservation-related load/store patterns.
- `dis_int_shift`, `gen_byterev32`, `gen_byterev16`, `dis_int_ldst_rev`: shift and byte-reversed load/store helpers.
- `dis_proc_ctl`: CR/XER/SPR/TBR moves, VSX/GPR transfer helpers, and dirty helper calls for time base reads.
- `dis_cache_manage`: cache hint/block-clear/invalidate decoders and I-cache invalidation stop setup.
- Floating-point helper APIs: `set_round_to_Oddmode`, `get_IR_roundingmode`, `get_IR_roundingmode_DFP`, `Check_NaN`, `Complement_non_NaN`.
- Floating-point decoders: `dis_fp_load_prefix`, `dis_fp_load`, `dis_fp_store_prefix`, `dis_fp_store`, `dis_fp_arith`, `dis_fp_multadd`, `do_fp_tsqrt`, `_do_fp_tdiv`, `do_fp_tdiv`, `dis_fp_tests`, `dis_fp_cmp`, `dis_fp_round`.
- Partial `dis_fp_pair_prefix`: visible cases cover VSX pair/scalar/vector prefixed loads and stores up to the beginning of `pstxv0`/`pstxv1`.

These APIs depend on translator-wide helpers and globals defined outside the chunk, including field extractors (`ifieldOPC`, `IFIELD`, `ifieldReg*`), EA builders (`ea_rAor0_simm`, `ea_rAor0_idxd`, `calculate_prefix_EA`), state accessors (`getIReg`, `putIReg`, `getGST`, `putGST`, CR/XER/FPSCR helpers), VEX IR constructors (`mkexpr`, `binop`, `unop`, `triop`, `qop`, `load`, `store`, `stmt`), target mode globals (`mode64`, `host_endness`, `guest_CIA_curr_instr`), and ABI/arch callbacks (`VexAbiInfo`, `VexArchInfo`, dirty helpers).

## Control Flow

Most decoders follow the same shape:

1. Extract opcode fields and register/immediate operands from `theInstr`.
2. Derive `ty` from `mode64` and allocate IR temporaries.
3. Reject prefixed encodings via `PREFIX_CHECK` unless the helper is explicitly for prefixed forms.
4. Validate reserved bits, opcode forms, mode constraints, and update-form hazards.
5. Switch on primary opcode and then secondary opcode/form bits.
6. Emit IR side effects to guest registers, CR/XER/FPSCR/special registers, memory, or the current disassembly result.
7. Return `True`; invalid forms print a diagnostic and return `False`.

Important departures from the pattern:

- Some instructions return early after writing their destination (`cnttzw`, `cnttzd`, popcount cases, GPR/FPR move cases, prefixed vector helpers).
- Branch, trap, syscall, and cache invalidation helpers mutate `DisResult` and may force `Dis_StopHere`.
- String load/store generation emits repeated conditional `IRStmt_Exit` statements to model byte-count-dependent early exit.
- Store-conditional helpers use `stmt_load(resSC, address, value)` to model conditional store success and update CR0.
- Prefixed helpers share code paths with non-prefixed word forms by forcing or remapping opcode bits in some cases.

## State And Side Effects

Guest integer state is updated through `putIReg`; floating-point state through `putFReg`; VSX/vector state through `putVSReg`; special registers through `putGST` and narrower helpers for CR, XER, LR, CTR, FPSCR-derived fields, and cache-management metadata.

Memory side effects include ordinary loads/stores, endian-sensitive quadword/vector sequences, update-form address writeback, byte-reversed loads/stores, string/multiple load/store loops, cache block zeroing, load-reserve/store-conditional modeling, and I-cache invalidation markers.

Condition and exception-related state is partial by design:

- Integer compares update CR field bits and SO.
- Record-form integer logical/rotate/shift operations update CR0.
- Arithmetic right shifts update XER CA and optionally CA32 for ISA 3.0 handling.
- Store-conditionals update CR0 EQ and SO as success/failure.
- Floating-point record-form operations clear CR1, but many comments explicitly say FPRF/exception flag setting is not fully implemented.
- Traps emit `Ijk_SigTRAP` exits.
- Syscalls set a syscall flag and stop with `Ijk_Sys_syscall`.

## Dependencies And Integration Signals

The chunk relies on the larger PPC translator dispatch to call these helpers only for appropriate opcode families and to pass feature gates such as `allow_isa_3_0`, `allow_isa_3_1`, `allow_scv`, and arch information. Several visible helpers still perform their own feature/mode checks, especially for 64-bit-only operations and ISA 3.0/3.1 variants.

Endian behavior is a recurring dependency. Quadword integer load/store, reserve/conditional quadword operations, VSX vector load/store, and prefixed VSX pair operations branch on `host_endness` and sometimes intentionally differ between word and prefixed forms.

Dirty helper integration appears in time-base reads via `ppcg_dirtyhelper_MFTB` and a PPC32 SPR helper. Branch and syscall helpers integrate with ABI hooks for red-zone hints and syscall convention flags.

## Risks And Notable Edge Cases

- The chunk starts after the beginning of `dis_modulo_int`; earlier modulo cases, setup variables, and outer switch context are outside this report. Visible signed modulo code deliberately computes the divide even after constructing masks for undefined divisor cases, which relies on VEX/backend behavior and existing Valgrind expectations.
- Some visible comments call out incomplete architectural behavior: `lq` XER changes are not implemented, FPRF updates are mostly FIXME, floating-point exception status is simplified, and VSX/GPR move resource availability is not modeled.
- Several update-form loads/stores reject architecturally invalid `rA == 0` or destination/source overlap cases, but comments note string load instructions do not fully reject all RA-in-load-range hazards.
- Memory-reservation modeling is approximate: comments state Valgrind relies on single-thread scheduling and cancels reservations on scheduler switches rather than fully tracking all intervening stores.
- Cache management mostly treats hints/flushes as no-ops except `dcbz`/`dcbzl` memory clearing and `icbi` invalidation. Some L-field validation was relaxed to match hardware behavior.
- `dis_vector_permute_prefix` has a guard `if ((opc1 != 0x22) && (opc2 != 0)) return False;`; because this uses `&&`, encodings with `opc1 == 0x22` and unsupported `opc2` flow to the switch and are rejected there, while encodings with `opc2 == 0` but non-`0x22` primary opcode also enter. This may be intentional for form matching elsewhere, but it is a local correctness point worth cross-checking against the dispatcher.
- `dis_fp_round` returns `True` for `opc1 == 0x3B` with unrecognized `opc2` after checking only `fcfids`/`fcfidus`; that means some non-matching primary-opcode-`0x3B` forms could be treated as decoded no-ops if dispatch can reach this helper.
- `dis_fp_pair_prefix` is cut off at line 14412 while handling `pstxv0`/`pstxv1`; writeback/store behavior for that case and the function's closing validation are outside this chunk.

## Unresolved Cross-Chunk References

- `dis_modulo_int` begins before line 7200. The visible first lines are the tail of a previous modulo case before `moduw`; the report cannot verify that function's full opcode dispatch, temporary declarations, or final shared writeback path except where visible.
- The main decoder dispatch table is outside this chunk, so the exact call ordering and feature-gate preconditions for these helpers must be verified in another chunk.
- Core helpers/macros such as `PREFIX_CHECK`, `PrefixType`, `prefix_instruction`, `calculate_prefix_EA`, `MASK32`, `MASK64`, `ROTL`, `gen_POPCOUNT`, CR/XER/FPSCR helpers, `stmt_load`, `make_redzone_AbiHint`, and floating-point classification helpers are referenced but defined outside this chunk.
- `dis_fp_pair_prefix` continues after line 14412. The visible `pstxv0`/`pstxv1` case has initialized operands and EA calculation but has not yet performed the stores or returned.
- Subsequent floating-point, VSX, and dispatcher-level logic after this chunk likely completes the FP-pair helper family and should be merged with this report before producing the final per-file research document.


### chunk_23f78324d4fd_0003 lines 14413-20923

# Chunk Research: chunk_23f78324d4fd_0003

Source: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 14413-20923

## Scope

This chunk starts in the tail of `dis_fp_pair_prefix` and ends inside the opening `cntlzdm` case of `dis_logical_mask_bits`. It covers several PowerPC guest-to-IR translator families:

- Floating-point pair, merge, move, and FPSCR instructions.
- Decimal floating point helper routines and DFP instruction translators.
- AltiVec/VSX data stream, processor control, element insert/extract, rotate, count, conversion, and vector arithmetic translators.
- The beginning of logical mask bit instructions, with the implementation continuing after the requested range.

Most functions translate a decoded PowerPC instruction into VEX IR by extracting instruction fields, validating forms and ISA availability, emitting disassembly text with `DIP`, creating IR temporaries, calling `assign`, and updating guest state through `put*` helpers.

## APIs And Entry Points

### Floating-Point Translators

- `dis_fp_pair(prefix, theInstr)` handles `lfdpx`, `stfdpx`, `lfdp`, and `stfdp`. It enforces even FPR pair starts, computes high and low effective addresses with `ea_rAor0_idxd` or `ea_rAor0_simm`, and loads/stores two adjacent FPRs.
- `dis_fp_merge(prefix, theInstr)` handles `fmrgew` and `fmrgow` by reinterpreting F64 registers as I64, extracting high or low 32-bit words, combining them with `Iop_32HLto64`, and writing an F64 result.
- `dis_fp_move(prefix, theInstr)` handles `fcpsgn`, `fneg`, `fmr`, `fnabs`, and `fabs`. `fcpsgn` manually combines the sign bit from `frA` with magnitude bits from `frB`; other cases map to simple F64 IR ops. If Rc is set, CR1 is cleared.
- `dis_fp_scr(prefix, theInstr, GX_level)` handles FPSCR moves and field mutations: `mtfsb1`, `mcrfs`, `mtfsb0`, `mtfsfi`, `mffs` variants, and `mtfsf`. It uses masked guest-state reads/writes and has GX-level handling for DFP/W-bit forms.

### DFP Helpers

The chunk defines DFP constants for long and extended formats, G/T field masks, exponent limits, digit counts, and temporary logical macros used only within the helper block.

Helper APIs include:

- `generate_store_DFP_FPRF_value(irType, src, vbi)` computes and stores the DFP FPRF classification for D128 values via the clean helper `generate_DFP_FPRF_value_helper`.
- `Gfield_encoding(lmexp, lmd32)` maps the left-most digit and leading exponent bits into the DFP G-field encoding.
- `Get_lmd(lmd, gfield_0_4)` decodes the left-most digit from G-field bits.
- `bcd_digit_inval(bcd_u, bcd_l)` returns an all-ones invalid mask if any BCD digit in a 60-bit string exceeds 9.
- `Generate_neg_sign_mask`, `Generate_pos_sign_mask`, `Generate_sign_bit`, and `Generate_inv_mask` validate and encode BCD sign nibbles.
- `Generate_132_bit_bcd_string(...)` expands DPD chunks from a D128 encoding into top/mid/low BCD chunks.
- `Count_zeros`, `Count_leading_zeros_60`, and `Count_leading_zeros_128` count leading zero decimal digits across BCD strings.
- `Check_unordered(val)` recognizes DFP NaN encodings from the G-field.

### DFP Translators

DFP instruction translation APIs in this chunk include:

- Arithmetic: `dis_dfp_arith`, `dis_dfp_arithq` for `dadd`, `dsub`, `dmul`, `ddiv` and quad forms.
- Logical shifts: `dis_dfp_shift`, `dis_dfp_shiftq` for left/right DFP shifts.
- Format conversion: `dis_dfp_fmt_conv`, `dis_dfp_fmt_convq` for D32/D64/D128 and integer conversion forms, including vector-I128 conversion forms `dcffixqq` and `dctfixqq`.
- Rounding: `dis_dfp_round`, `dis_dfp_roundq`.
- Quantize/significance rounding: `dis_dfp_quantize_sig_rrnd`, `dis_dfp_quantize_sig_rrndq`.
- Exponent extract/insert: `dis_dfp_extract_insert`, `dis_dfp_extract_insertq`.
- Comparison and tests: `dis_dfp_compare`, `dis_dfp_exponent_test`, `dis_dfp_class_test`, `dis_dfp_significant_digits`.
- BCD/DPD conversion: `dis_dfp_bcd`, `dis_dfp_bcdq`.

These translators rely heavily on DFP-specific IR ops such as `Iop_AddD64`, `Iop_AddD128`, `Iop_ExtractExpD64`, `Iop_InsertExpD128`, `Iop_DPBtoBCD`, `Iop_BCDtoDPB`, `Iop_QuantizeD64`, and `Iop_RoundD128toInt`.

### AltiVec And VSX Translators

- `dis_av_datastream(prefix, theInstr)` handles `dst`, `dstt`, `dstst`, `dststt`, `dss`, and `dssall`; these emit disassembly and validate reserved fields but do not generate memory-side effects.
- `dis_av_procctl(prefix, theInstr)` handles `mfvscr` and `mtvscr`, moving between vector registers and `PPC_GST_VSCR`.
- `dis_av_extend_sign_count_zero(prefix, theInstr, allow_isa_3_0)` handles LSB zero counts into a GPR, vector negation, parity, sign-extension forms, and ISA 3.0 vector count-trailing-zero forms.
- `dis_av_rotate(prefix, theInstr)` implements vector rotate-left-and-mask insert/AND forms for word and doubleword elements.
- `dis_av_insert_element(prefix, theInstr)` inserts bytes, halfwords, words, and doublewords from GPR or VSR/vector sources into vector registers using right-indexed helper semantics, with left-indexed forms converted by subtracting from the maximum byte index.
- `dis_av_extract_element(prefix, theInstr)` extracts unsigned byte/halfword/word elements from vector registers into GPRs.
- `dis_vx_conv(prefix, theInstr, opc2)` handles a large set of VSX scalar/vector conversion instructions between F64/F32, signed/unsigned integers, and VSR vector formats.
- `dis_vxv_dp_arith(prefix, theInstr, opc2)` handles vector double-precision VSX add/sub/mul/div/sqrt, fused multiply-add/sub variants, and vector software-test divide/sqrt instructions.
- `dis_vxv_sp_arith(prefix, theInstr, opc2)` handles vector single-precision add/sub/mul/div/sqrt, fused multiply-add/sub variants, and software-test divide/sqrt instructions.
- `dis_av_count_bitTranspose(prefix, theInstr, opc2)` handles vector count-leading-zero, population count by byte/halfword/word/doubleword, `vgbbd`, and `vbpermd`.
- `dis_logical_mask_bits(prefix, theInstr, vbi)` begins at the end of the chunk and handles scalar logical mask bit instructions. Only its setup and the beginning of the shared X-form group are visible here.

## Control Flow

Most translators follow the same control-flow pattern:

1. Decode instruction fields with `ifield*` and `IFIELD`.
2. Reject prefixed forms via `PREFIX_CHECK` or `vassert(!prefix_instruction(prefix))`.
3. Validate primary opcode and reserved bits.
4. Select instruction behavior with a `switch` over `opc1`, `opc2`, or an instruction subfield.
5. Emit IR by assigning temps and writing guest state.
6. Return `True` for translated forms and `False` for unrecognized or invalid forms.

Floating-point and DFP functions commonly set CR1 to zero for Rc forms because exception status is not modeled. DFP compare/test functions write both the requested CR field and FPCC. Several DFP class/test functions build masks from comparisons rather than using C control flow because the generated result must be an IR expression evaluated at guest runtime.

The DFP BCD paths have larger internal branches:

- Decode (`ddedpd`, `ddedpdq`) converts DPD to BCD and repacks unsigned or signed BCD strings depending on `sp`.
- Encode (`denbcd`, `denbcdq`) validates digits and signs, constructs DFP significands when valid, and substitutes a NaN-like invalid result when invalid.

VSX conversion has a two-stage structure. The first switch prepares typed source temps for classes of opcodes, then the second switch emits opcode-specific destination IR. Vector double/single arithmetic also groups opcode cases by shared arithmetic shape and chooses the exact IR op and operand ordering inside nested switches.

The visible tail begins with an incomplete previous function body: lines 14413-14440 finish a prefixed FP pair store path, including host-endian ordering of V128 halves. The visible range also ends inside `dis_logical_mask_bits`, after `cntlzdm` has started computing mask-derived intermediate values; the rest of that function is outside this chunk.

## State And Side Effects

Guest architectural state touched in this chunk includes:

- FPR/DFP registers through `getFReg`, `putFReg`, `getDReg`, `putDReg`, `getDReg32`, `putDReg32`, `getDReg_pair`, and `putDReg_pair`.
- Vector and VSX state through `getVReg`, `putVReg`, `getVSReg`, and `putVSReg`.
- GPRs through `getIReg` and `putIReg`.
- FPSCR/FPCC/C bits through `getGST_masked`, `getGST_masked_upper`, `putGST_masked`, `putGST_field`, `putC`, and `putFPCC`.
- CR fields through `putGST_field(PPC_GST_CR, ...)`, `putCR321`, and `putCR0`.
- VSCR through `getGST(PPC_GST_VSCR)` and `putGST(PPC_GST_VSCR, ...)`.
- Memory only in the FP pair load/store paths, using `load` and `store` at computed effective addresses.

The generated IR depends on global translation mode and host/guest settings:

- `mode64` selects 32-bit vs 64-bit address/register operations and affects population-count handling.
- `host_endness` controls ordering for the prefixed FP pair store fragment at the chunk start.
- `GX_level` enables DFP/FPSCR extended behaviors in `dis_fp_scr`.
- `allow_isa_3_0` gates ISA 3.0 vector count-trailing-zero instructions.
- `VexAbiInfo* vbi` is passed into helper-backed paths for clean helper calls and bit extraction/popcount helpers.

## Dependencies

This chunk depends on translator infrastructure defined elsewhere in the same file or VEX:

- Instruction field extractors: `ifieldOPC`, `ifieldRegDS`, `ifieldRegA`, `ifieldRegB`, `ifieldOPClo8`, `ifieldOPClo9`, `ifieldOPClo10`, `ifieldRegXT`, `ifieldRegXA`, `ifieldRegXB`, `ifieldBIT0`, `IFIELD`.
- IR construction helpers: `newTemp`, `assign`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `binop`, `unop`, `triop`, `qop`, `load`, `store`, `IRExpr_ITE`.
- Register/state helpers: all `get*Reg`/`put*Reg` families, `getGST*`, `putGST*`, `putCR*`, `putFPCC`, `putC`.
- Address helpers: `ea_rAor0_idxd`, `ea_rAor0_simm`.
- Vector helpers: `breakV128to4x32`, `breakV128to4xF64`, `mkV128from32`, `mkOr4_V128`, `mkOr4_V128_expr`, `mkXOr4_32`, `extract_field_from_vector`, `insert_field_into_vector`.
- Floating-point helpers: `get_IR_roundingmode`, `get_IR_roundingmode_DFP`, `handle_SNaN_to_QNaN_32`, `is_NaN`, `getNegatedResult`, `getNegatedResult_32`, `do_fp_tsqrt`, `_do_fp_tdiv`.
- Bit and helper-call support: `gen_POPCOUNT`, `gen_vpopcntd_mode32`, `extract_bits_under_mask`, `popcnt64`, `fnptr_to_fnentry`, `mkIRExprCCall`.
- Diagnostics and assertions: `DIP`, `vex_printf`, `vassert`, `vpanic`.

The DFP FPRF helper calls the C helper `generate_DFP_FPRF_value_helper`, which is not defined in this chunk. The logical mask translator calls `extract_bits_under_mask` and `popcnt64`; their implementations and the rest of `dis_logical_mask_bits` are outside this range.

## Risks And Edge Cases

- The chunk begins and ends at function boundaries that are not clean: the first visible lines are a tail fragment of `dis_fp_pair_prefix`, and the final function is incomplete. Any merged report must reconcile those with adjacent chunks.
- DFP exception modeling is intentionally incomplete. Many comments state that inexact and hardware exception bits are not simulated; Rc forms often clear CR1 rather than reporting real exception state.
- `dis_dfp_arith`, `dis_dfp_arithq`, `dis_dfp_shift`, and `dis_dfp_shiftq` have switches without explicit default failure before writing the destination. They are likely called only after higher-level opcode dispatch has narrowed valid cases, but standalone misuse could write an uninitialized temp.
- DFP BCD encoding uses all-ones/all-zero masks to select between valid packed results and invalid encodings. These paths are dense and sensitive to nibble ordering, sign encodings, and left-vs-right indexing.
- Several vector element insertion cases compute adjusted indices but then pass `rA` directly in right-indexed variants after assigning `adj_index`. This may be intentional because the helper masks internally, but it is worth cross-checking with helper semantics.
- `dis_av_extend_sign_count_zero` writes the result of `vclzlsbb`/`vctzlsbb` through `putIReg(rT_addr, Iop_32Uto64(...))` without a visible 32-bit-mode alternative in this chunk.
- Some VSX single-precision operations note precision or backend limitations. `xvaddsp`, `xvmulsp`, and `xvsubsp` comments say the backend ignores rounding mode; `xvdivsp` and `xvsqrtsp` are emulated through F64 operations and truncation.
- Saturating conversion paths contain instruction-specific NaN/underflow/overflow precedence, including a comment that hardware behavior for `xvcvdpuxws` appears not to match the ISA.
- ISA gating is local and mixed: most functions only reject prefixed forms, while `vctz*` additionally require `mode64` and `allow_isa_3_0`.

## Unresolved Cross-Chunk References

- Lines 14413-14440 finish `dis_fp_pair_prefix`, whose signature, setup, and earlier cases are in the previous chunk.
- Higher-level dispatch that decides when these translator functions are called is outside this chunk. Some functions rely on that dispatch to avoid unsupported opcode cases.
- `generate_DFP_FPRF_value_helper`, `extract_bits_under_mask`, `popcnt64`, `gen_POPCOUNT`, `gen_vpopcntd_mode32`, vector field insertion/extraction helpers, and floating test helpers are outside this range.
- `dis_logical_mask_bits` starts at line 20871 but continues after line 20923. Only its setup and the beginning of the shared `cntlzdm`/`pextd`/`cfuged`/`cnttzdm` group are visible here.
- The higher-level ISA feature selection for DFP, VSX, and AltiVec translators is not visible in this chunk, except for local checks like `GX_level` and `allow_isa_3_0`.


### chunk_2034571e9dba_0004 lines 20924-27344

# Chunk Research: chunk_2034571e9dba_0004

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`
Line range: 20924-27344

## Scope

This chunk covers the middle of Valgrind VEX's PowerPC-to-IR translator. It begins inside the tail of `dis_logical_mask_bits`, then defines a sequence of Altivec/VSX decode helpers for logical mask-bit operations, floating-point comparisons, scalar and vector VSX arithmetic, miscellaneous VSX instructions, VSX loads/stores/moves, paired vector load/store, and quad-precision VSX operations. It ends inside `dis_vx_permute_misc`, after decoding only the first part of `xxpermdi`.

The code is not standalone. It relies on translator-wide helpers and state declared earlier in `guest_ppc_toIR.c`, including instruction field extractors, guest register accessors, IR construction helpers, floating-point classification helpers, effective-address helpers, and global translation state such as `mode64`, `host_endness`, and the current IRSB.

## APIs And Decoder Surface

- Tail of `dis_logical_mask_bits` handles scalar mask-bit instructions already entered before this chunk: `pextd`, `cfuged`, `cnttzdm`, and `pdepd`. It writes a GPR with `putIReg`.
- `dis_vector_logical_mask_bits(UInt prefix, UInt theInstr, UInt opc2, const VexAbiInfo* vbi)` decodes vector mask-bit operations:
  - `vgnb` gathers every Nth bit into a GPR, with range validation for `N` in 2..7.
  - `vcfuged`, `vpextd`, `vpdepd`, `vclzdm`, and `vctzdm` operate on the high and low 64-bit lanes independently and write a vector register with `putVReg`.
- `ppc_cmp_t` defines PPC comparison condition constants used by VSX vector FP compare helpers: equal, greater-than, greater-or-equal, and less-than.
- `get_fp_cmp_CR_val(IRExpr*)` maps VEX `Iop_CmpF64` condition encodings into PPC CR/FPCC condition bits.
- Floating-point max/min helpers `_get_maxmin_fp_NaN`, `_get_maxmin_fp_cmp`, and `get_max_min_fp` implement PPC special handling for signed zero, QNaN, and SNaN.
- `_get_vsx_rdpi_suffix` and `_do_vsx_fp_roundToInt` support VSX double-precision round-to-integer instruction families and choose the VEX rounding mode.
- `dis_vxv_misc` decodes miscellaneous vector VSX FP instructions, including reciprocal estimates, reciprocal-square-root estimates, vector max/min, copy-sign, abs/negative-abs/negate, and round-to-integer variants for SP/DP lanes.
- `dis_vxs_arith` decodes scalar VSX arithmetic: scalar SP/DP add, subtract, multiply, divide, sqrt, multiply-add/subtract and negative multiply-add/subtract variants, plus `xstdivdp` and `xstsqrtdp` test instructions that write CR fields.
- `dis_vx_cmp` handles scalar VSX DP compare to CR/FPCC for `xscmpudp` and `xscmpodp`.
- `do_vvec_fp_cmp` and `dis_vvec_cmp` implement vector VSX FP compare instructions for DP and SP, optionally recording aggregate all-true/all-false status into CR6.
- `dis_load_vector_special` handles `lxvkq`, mapping a restricted immediate to predefined quad-precision constants.
- `dis_vxs_misc` is a large scalar/misc VSX decoder. It covers exponent compare/extract/insert, word extract/insert, scalar DP abs/copy-sign/min/max/test-data-class, byte/halfword/word/doubleword reverse instructions, half-precision and bfloat16 conversions, splats, and vector test-data-class/insert-exponent variants.
- `dis_vx_misc` covers scalar DP compare-style operations and Type-C min/max instructions, handling NaN/SNaN result masking before writing `XT`.
- `dis_vx_logic` decodes VSR logical operations: `xxlxor`, `xxlor`, `xxlnor`, `xxland`, `xxlandc`, `xxlorc`, `xxlnand`, and `xxleqv`.
- `dis_vx_load` decodes indexed VSX loads and several byte/halfword/word/doubleword lane-loading forms, including `lxsiwzx`, `lxsiwax`, `lxvr*`, `lxvx`, `lxvl`, `lxvll`, `lxvwsx`, `lxsspx`, `lxsdx`, `lxsibzx`, `lxsihzx`, `lxvd2x`, `lxvdsx`, `lxvw4x`, `lxvh8x`, and `lxvb16x`.
- `dis_vx_move` handles `mfvsrld`, `mfvsrdd`, and `mtvsrws`-style VSR/GPR moves and splats.
- `dis_vsx_vector_paired_load_store` handles paired vector load/store `lxvpx` and `stxvpx`.
- `dis_vx_store` decodes indexed VSX stores: `stxsiwx`, `stxvx`, `stxvl`, `stxvll`, `stxsspx`, `stxsdx`, `stxsibx`, `stxsihx`, `stxvd2x`, `stxvw4x`, `stxvh8x`, and `stxvb16x`.
- `dis_vx_Scalar_Round_to_quad_integer` handles quad-precision round-to-integer instructions `xsrqpi`, `xsrqpix`, and `xsrqpxp`.
- `dis_vx_Floating_Point_Arithmetic_quad_precision` handles quad-precision arithmetic and conversion instructions such as `xsaddqp`, `xsmulqp`, `xsmaddqp`, `xsmsubqp`, negative FMA variants, `xssubqp`, `xsdivqp`, `xssqrtqp`, and several `xscv*` conversion forms.
- `dis_vx_scalar_quad_precision` handles quad-precision compare, copy-sign, compare-to-CR/FPCC, exponent compare, Type-C min/max, test data class, abs/negate/extract/insert exponent/significand operations.
- The chunk ends inside `dis_vx_permute_misc` after starting `xxsldwi` and `xxpermdi`; the rest of this decoder is outside the range.

## Control Flow

Most functions follow the same decode pattern:

1. Extract primary opcode, secondary opcode, register fields, immediates, and record bits with `ifield*`/`IFIELD`.
2. Reject prefixed encodings with `PREFIX_CHECK` or `vassert(!prefix_instruction(prefix))` where the instruction class has no prefixed form.
3. Validate the primary opcode, usually `0x3C` for VSX XX-form decoders or `0x1F`/`0x04` for indexed/vector forms.
4. Read source registers or memory into IR temporaries with `getVSReg`, `getVReg`, `getIReg`, `load`, and effective-address helpers.
5. Dispatch on `opc2` or subfields such as `inst_select`, `uim`, `R`, `RMC`, and record bits.
6. Build VEX IR expressions using arithmetic, comparison, vector-lane, conversion, rounding, classification, and bitwise IROps.
7. Commit results to guest state with `putVSReg`, `putVReg`, `putIReg`, `putGST_field`, `putFPCC`, `generate_store_FPRF`, or memory `store`.
8. Return `True` on handled instructions and `False` after printing a diagnostic for unrecognized opcodes or invalid subfields.

Several cases intentionally return early after writing CR/FPCC or FPRF side effects, for example scalar compare/test-data-class and half/quad conversion paths. Load/store paths branch heavily on `host_endness` to assemble architected PPC element order from host-endian memory operations. Length-based load/store operations derive byte counts from the high byte of `rB`, clamp or mask counts greater than 16, and preserve untouched memory/register bytes with explicit masks.

## State And Side Effects

- Guest VSR state is the dominant output. Most VSX arithmetic, logical, misc, load, move, and quad-precision functions write VSRs with `putVSReg`.
- Altivec vector register state is written by `dis_vector_logical_mask_bits` through `putVReg`; `vgnb` is a visible exception that writes a GPR.
- GPR state is read for effective addresses and move/load-length fields, and written by scalar mask-bit operations, `vgnb`, `mfvsrld`, and scalar extract-significand/exponent paths that target integer registers.
- Memory state is read by `dis_vx_load`, `dis_vsx_vector_paired_load_store`, and the read-modify-write parts of length stores; memory is written by `dis_vx_store` and `stxvpx`.
- CR and FPCC state are updated by scalar FP compares, compare-exponent instructions, test-data-class instructions, vector compare record forms, `xstdivdp`, `xstsqrtdp`, and many quad-precision compare/test paths.
- FPRF state is updated by selected conversions and arithmetic through `generate_store_FPRF`, especially half/quad conversion and quad arithmetic paths.
- Translation control state is not mutated directly, but error paths return `False` to signal that an instruction was not decoded.

## Key Dependencies

- IR construction helpers: `newTemp`, `assign`, `mkexpr`, `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkV128`, `unop`, `binop`, `triop`, `qop`, `IRExpr_ITE`, `load`, and `store`.
- Register and guest-state helpers: `getIReg`, `putIReg`, `getVReg`, `putVReg`, `getVSReg`, `putVSReg`, `putGST_field`, `putFPCC`, and `generate_store_FPRF`.
- Instruction field helpers: `ifieldOPC`, `ifieldOPClo10`, `ifieldOPClo9`, `ifieldRegA`, `ifieldRegB`, `ifieldRegDS`, `ifieldRegXT`, `ifieldRegXS`, `ifieldRegXTp`, `ifieldRegXA`, `ifieldRegXB`, `ifieldSHW`, `ifieldDM`, `ifieldBIT10`, and `IFIELD`.
- Addressing helpers and global mode: `ea_rAor0_idxd`, `ea_rAor0`, `mkSzOp`, `mkSzImm`, `mode64`, and `host_endness`.
- Floating-point helpers: `get_IR_roundingmode`, `set_round_to_Oddmode`, `is_NaN`, `is_sNaN`, `is_Inf`, `is_Zero`, `is_Denorm`, `create_DCM`, `do_fp_tdiv`, `do_fp_tsqrt`, `getNegatedResult`, `Quad_precision_gt`, and vector conversion helpers for half/bfloat16.
- Mask-bit helpers from earlier in the file: `extract_bits_under_mask`, `deposit_bits_under_mask`, `count_bits_under_mask`, and `popcnt64`.
- VEX IROps used here include scalar FP/quad FP arithmetic and conversion ops, vector lane extraction/packing ops, endian-reversal ops, `Perm8x16`, and bitwise/shift/compare operations across I8/I16/I32/I64/V128/F64/F128.
- Diagnostics and safety use `DIP`, `vex_printf`, `vassert`, and `vpanic`.

## Risks And Invariants

- Prefix handling is an invariant. Most functions in this chunk reject prefixed instructions, while a few bfloat16 conversion branches also explicitly require `!prefix`; mixing those conditions can cause wrong decoding for ISA 3.1-era forms.
- Primary opcode checks are part of decoder routing. A helper called with the wrong `opc1` returns `False`; dispatch tables outside this chunk must match these expectations.
- Endianness is high-risk in load/store code. Many cases manually split V128 values into 32-bit stores or reconstruct vectors from byte/halfword loads. `host_endness` determines lane order and whether post-load reversal or address adjustment is required.
- Length-based load/store semantics are subtle. `lxvl`, `lxvll`, `stxvl`, and `stxvll` clamp or mask the byte count from `rB >> 56`; they also preserve bytes outside the requested range. Off-by-one errors in masks or shifts would change architected memory state.
- Several instructions intentionally leave unused vector lanes undefined architecturally, but this implementation often writes zero or copies full vectors for convenience. Any later refactor must preserve the chosen defined IR behavior if tests depend on it.
- Floating-point exception flags are often not implemented. Comments explicitly note missing exception behavior for ordered/unordered compares, SNaN invalid operation, and Type-C quad min/max. The current IR prioritizes data result and CR/FPCC/FPRF updates where implemented.
- NaN/SNaN and signed-zero logic is hand-coded. The max/min and round-to-integer helpers rely on exact masks such as `0x0008000000000000`, `0x8000000000000000`, and exponent/significand masks.
- Quad-precision operations depend on VEX F128 IROps and classification helpers. If backend support is incomplete or platform-specific, these decoder paths may compile but fail at lowering.
- Some `DIP` strings appear inconsistent with comments or case names, for example move/store labels around `mfvsrdd`/`mtvsrws` and `stxvh8x`; these are diagnostic risks rather than core semantic risks unless tests compare disassembly output.
- `dis_vx_misc` has `trap_enabled` hardcoded to zero, so the SNaN trap-preserve path is effectively dormant in this chunk.
- The chunk begins and ends mid-function. Local syntax or control-flow analysis must account for braces and cases outside the requested line range.

## Unresolved Cross-Chunk References

- The first lines are the continuation of `dis_logical_mask_bits`; its function signature, primary opcode setup, and earlier `cntlzdm` path are in the previous chunk.
- `dis_vx_permute_misc` continues after line 27344. The completion of `xxpermdi`, later permute/select cases, default handling, and final return are unresolved here.
- Top-level dispatch into these helpers is outside this chunk, including ISA feature gating, how `opc2` is selected for each helper, and how `allow_isa_3_0` is passed.
- Definitions for core translator helpers and globals are outside this chunk: field extractors, register accessors, effective-address builders, IR helpers, FPRF/FPCC helpers, classification helpers, `PREFIX_CHECK`, `SIGN_BIT`, `SIGN_MASK`, and ABI-dependent helper calls.
- Correctness of half-precision, bfloat16, and F128 operations depends on VEX IROp semantics and backend lowering outside this source range.
- Memory exception behavior, alignment behavior, and PPC architectural traps are not resolved in this chunk; the visible code builds IR loads/stores but does not show the surrounding VEX memory fault model.


### chunk_5428d46bbf27_0005 lines 27345-33915

# Chunk Research: chunk_5428d46bbf27_0005

Source path: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 27345-33915

## Scope

This chunk contains the tail of VSX permute/misc decoding, then a large set of PowerPC AltiVec/Vector/VSX translation helpers. The code maps decoded PPC opcodes to VEX IR for vector loads/stores, integer arithmetic, quadword operations, logical operations, comparisons, multiply-sum, polynomial multiply, shifts, permutes, absolute difference, decimal/BCD operations, AES/SHA helpers, vector byte-mask operations, floating-point vector arithmetic/compare/convert, transactional memory stubs, and the beginning of a VSX opcode lookup table.

## APIs And Entry Points

- `dis_av_load(vbi, prefix, theInstr)` decodes AltiVec X-form vector loads: `lvsl`, `lvsr`, `lvebx`, `lvehx`, `lvewx`, `lvx`, and `lvxl`.
- `dis_av_store(prefix, theInstr)` decodes AltiVec X-form vector stores: `stvebx`, `stvehx`, `stvewx`, `stvx`, and `stvxl`.
- `dis_av_arith(prefix, theInstr)` handles many VX-form integer vector arithmetic instructions: add/subtract modulo and saturating variants, min/max/average, byte/halfword/word/doubleword multiply forms, vector divide/modulo, extended divide, and partial sum instructions.
- `dis_vx_quadword_arith(prefix, theInstr)` handles 128-bit integer vector operations: quadword rotate/shift, signed/unsigned compare, divide/modulo, mask rotate, add/subtract extended modulo/carry, and `vbpermq`.
- `dis_av_logic(prefix, theInstr)` maps vector boolean ops: `vand`, `vandc`, `vor`, `vxor`, `vnor`, `vorc`, `vnand`, `veqv`.
- `dis_av_cmp(prefix, theInstr)` handles integer vector comparisons, including equal, not equal, not equal or zero, signed/unsigned greater-than, and CR6 update for dot-form instructions.
- `dis_av_multarith(prefix, theInstr)` handles VA-form multiply-add and multiply-sum instructions including `vmhaddshs`, `vmhraddshs`, `vmladduhm`, `vmsumudm`, and byte/halfword multiply-sum variants.
- `dis_av_polymultarith(prefix, theInstr)` maps polynomial multiply-sum byte/halfword/word/doubleword ops to polynomial VEX IROps.
- `dis_av_shift(prefix, theInstr)` handles vector rotates, shifts, arithmetic shifts, octet shifts, and VN-form `vsldbi`/`vsrdbi`.
- `dis_av_permute(prefix, theInstr)` covers `vsel`, `vperm`, `vpermxor`, `vpermr`, `vsldoi`, merge, extract/insert, splat, and even/odd word merge operations.
- `dis_abs_diff(prefix, theInstr)` implements unsigned absolute difference for byte/halfword/word lanes.
- `dis_av_mult10(prefix, theInstr)` handles 128-bit decimal-style multiply-by-10 and carry/extended forms.
- `dis_av_pack(prefix, theInstr)` handles pack, saturating pack, pixel pack/unpack, and sign-extension unpack instructions.
- `dis_av_cipher(prefix, theInstr)` maps AES-style vector cipher instructions to VEX cipher IROps.
- `dis_av_hash(prefix, theInstr)` maps SHA sigma word/doubleword instructions to `Iop_SHA256`/`Iop_SHA512`.
- `_get_quad_modulo_or_carry(vecA, vecB, cin, modulo)` is a local helper for 128-bit add/subtract modulo/carry built from four 32-bit steps.
- `copy_MSB_bit_fields(src, size, vbi)` extracts MSBs from vector elements into a GPR mask using `extract_bits_under_mask`.
- `dis_VSR_byte_mask(prefix, theInstr, vbi)` handles mask expand/extract, GPR-to-mask vector construction, and count-mask-bit instructions.
- `bcd_sign_code_adjust(ps, tmp)` adjusts BCD sign nibbles after BCD add/sub when `ps` changes the expected sign code.
- `dis_av_bcd_misc(prefix, theInstr, vbi)` handles `bcdcpsgn.` and sets CR6 from BCD sign/zero/validity.
- `dis_av_bcd(prefix, theInstr, vbi)` handles BCD add/sub, decimal shifts/truncation, BCD/zoned/national conversions, and CR6 construction.
- `dis_av_fp_arith(prefix, theInstr)` handles AltiVec single-precision vector FP arithmetic and estimates.
- `dis_av_fp_cmp(prefix, theInstr)` handles FP vector comparisons and optional CR6 updates.
- `dis_av_fp_convert(prefix, theInstr)` handles fixed-point/FP conversions and FP rounding instructions.
- `dis_transactional_memory(prefix, theInstr, nextInstr, vbi, dres)` stubs PPC transactional memory decoding.
- `struct vsx_insn` and `vsx_xx2[]` begin a sorted VSX opcode-name lookup table; the table continues beyond this chunk.

## Control Flow

Most decoders follow the same pattern:

1. Extract instruction fields with helpers such as `ifieldOPC`, `ifieldRegDS`, `ifieldRegA`, `ifieldRegB`, `ifieldRegC`, `IFIELD`, `ifieldOPClo10`, and `ifieldOPClo11`.
2. Reject prefixed encodings via `PREFIX_CHECK`; comments state these instruction groups have no prefixed version.
3. Validate the primary opcode, usually `opc1 == 0x4` for AltiVec/Vector VX/VA forms or `opc1 == 0x1F` for load/store X-form.
4. Load guest vector/GPR inputs into VEX temporaries with `getVReg`, `getVSReg`, and `getIReg`.
5. Dispatch on secondary opcode bits with one or more `switch` statements.
6. Build VEX IR expressions using `unop`, `binop`, `triop`, `qop`, local helper expressions, and occasional clean/dirty helper calls.
7. Commit results with `putVReg`, `putVSReg`, `putIReg`, `store`, or CR helpers such as `putGST_field`, `putCR321`, and `set_AV_CR6`.
8. Return `True` for recognized translations and `False` after diagnostic `vex_printf` for unrecognized encodings.

Several functions have two-stage dispatch. `dis_vx_quadword_arith` first checks a 6-bit opcode for VA-form `vmsumcud`, then falls through to 11-bit VX-form cases, and then to 6-bit extended add/sub cases. `dis_av_permute`, `dis_av_pack`, and `dis_av_fp_arith` first try special VA-form or full-opcode groups, then apply extra operand constraints such as `vA_addr == 0` or `UIMM_5 == 0` before handling unary forms.

## State And Side Effects

- Vector register state is the main target. Most cases write `vD`, `vT`, or `vRT` via `putVReg`; the opening VSX cases write `putVSReg`.
- GPR state is affected by VSR byte-mask extract/count instructions through `putIReg`.
- Memory state is affected by vector load/store translation. Loads read aligned or element-aligned memory with `load`; stores write bytes/halfwords/words/vectors with `store`.
- `lvsl` and `lvsr` use dirty helpers (`ppc32g_dirtyhelper_LVS` or `ppc64g_dirtyhelper_LVS`) and explicitly declare guest vector-register write effects in `IRDirty.fxState`.
- Condition register state is modified by comparison dot forms, BCD instructions, quadword compare dot forms, and transactional-memory `tbegin.`. CR6 is updated by `set_AV_CR6` or `putGST_field(PPC_GST_CR, ..., 6)`, and quadword ordered compares can write an arbitrary CR field.
- Transactional memory is modeled by always failing `tbegin.`: it sets CR0, generates a TM reason, and calls `storeTMfailure(guest_CIA_curr_instr, tm_reason, guest_CIA_curr_instr + 4)`. Other TM instructions in this chunk are no-ops after decoding.
- The chunk uses many temporary IR values (`IRTemp`) to avoid direct scalar/vector manipulation and to expose lane operations to the VEX optimizer/backend.

## Dependencies

This chunk depends on earlier/later file-local infrastructure:

- Decode helpers and global state: `IFIELD`, `ifield*` accessors, `mode64`, `host_endness`, `guest_CIA_curr_instr`, `PREFIX_CHECK`, `DIP`, `vex_printf`, `vassert`.
- Guest state helpers: `getVReg`, `putVReg`, `getVSReg`, `putVSReg`, `getIReg`, `putIReg`, `putGST_field`, `putCR321`, `set_AV_CR6`, `vectorGuestRegOffset`.
- Addressing and memory helpers: `ea_rAor0_idxd`, `addr_align`, `load`, `store`, `mkNarrowTo32`, `mkNarrowTo8`.
- VEX IR constructors and IROps: `newTemp`, `assign`, `mkexpr`, `mkU*`, `mkV128`, `unop`, `binop`, `triop`, `qop`, `mkIRExprCCall`, `mkIRExprVec_*`, `unsafeIRDirty_0_N`, and a large set of vector integer/FP/crypto/BCD IROps.
- Numeric/vector helper routines: `expand8Ux16`, `expand8Sx16`, `expand16Ux8`, `expand16Sx8`, `breakV128to4x64U/S`, `mkV128from4x64U/S`, `Abs_Zero_Vector`, `absI64`, `dnorm_adj_Vector`, `negate_Vector`, `calculate_XER_CA_64`, and quad-precision compare helpers.
- Clean/dirty helpers through `VexAbiInfo`: `ppc32g_dirtyhelper_LVS`, `ppc64g_dirtyhelper_LVS`, `vbpermq_clean_helper`, `extract_bits_under_mask`, BCD validation/conversion helpers, and TM failure helpers.

## Notable Implementation Details

- Element loads (`lvebx`, `lvehx`, `lvewx`) load the whole aligned vector because non-selected destination bytes are undefined.
- Element stores compute lane index differently for host endianness before shifting the source vector down to the stored byte/halfword/word.
- `vperm`, `vpermr`, `xxperm`, and `xxpermr` mask steering values to 0-15 before `Iop_Perm8x16`, both to satisfy IR semantics and to hide irrelevant bits from Memcheck.
- Many wide operations are decomposed explicitly: 128-bit sums use 64-bit halves and carry detection, extended word divides shift operands before scalar division, and modulo operations compute `a - quotient * b`.
- `vbpermq` uses a clean helper rather than pure IROps because the previous IROp expansion exhausted internal temporary storage when several `vbpermq` instructions appeared in sequence.
- BCD code carefully avoids 64-bit compares in some paths for 32-bit mode, using 32-bit comparisons or helper functions when required.
- FP vector arithmetic consistently wraps inputs/results with `dnorm_adj_Vector`; however, comments note denormal handling still needs attention for `vexptefp` and `vlogefp`.
- The VSX `vsx_xx2[]` array is annotated as sorted by opcode and is intended for `get_VSX60_opc2()` outside this range.

## Risks And Gaps

- Saturating integer operations frequently include `TODO: set VSCR[SAT]`; the translated arithmetic result is produced but the VSCR saturation bit is not modeled in these cases.
- Transactional memory behavior is intentionally approximate: `tbegin.` always fails and all other TM instructions here are no-ops. This is practical for failure-path execution but not faithful for programs depending on successful transactions.
- BCD and decimal conversion logic is complex and branch-heavy; correctness depends on helper semantics for `is_BCDstring128`, zoned/national conversions, rounding, and overflow detection. Invalid BCD inputs sometimes force hardware-matching values such as zero despite architectural undefinedness.
- `copy_MSB_bit_fields` asserts on unsupported element size; callers in this chunk pass only 8/16/32/64.
- Several instructions emulate behavior through manual lane extraction and shifts. These are sensitive to lane ordering, IBM bit numbering, and host endianness assumptions.
- Floating-point estimate/log/exp instructions rely on VEX IROps and denormal adjustment wrappers, with comments indicating incomplete denormal-handling review.
- Many functions reject unexpected encodings only after some input temporaries have already been assigned; this is normal in VEX translation but means validation is interleaved with IR construction.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of the preceding VSX permute/misc decoder; the function header and earlier cases are outside this range.
- The top-level PPC dispatcher that decides when to call each `dis_av_*`, `dis_vx_*`, `dis_VSR_byte_mask`, and `dis_transactional_memory` helper is outside this chunk.
- Feature/ISA gating for these instruction groups is not visible here; this chunk mostly assumes the caller has routed legal candidate instructions.
- Definitions of key helper functions/macros and VEX IROps are outside the range, including register accessors, CR helpers, BCD helpers, quad-precision compare helpers, `generate_TMreason`, `storeTMfailure`, and the clean/dirty helper implementations.
- The `vsx_xx2[]` table starts at the end of the chunk and continues after line 33915, along with likely sibling VSX opcode tables and lookup logic.


### chunk_1562d0e9ccfb_0006 lines 33916-38280

# Chunk Research: chunk_1562d0e9ccfb_0006

Source: `sources/valgrind/VEX/priv/guest_ppc_toIR.c`  
Line range: 33916-38280

## Scope

This chunk covers the tail of the PowerPC VEX guest-to-IR translator. It starts in the VSX opcode metadata tables, defines several late PowerISA 3.0/3.1 helper decoders, contains almost all of the top-level `disInstr_PPC_WRK` primary-opcode dispatch, and ends with the exported `disInstr_PPC` wrapper.

The code is not a standalone module: it depends heavily on helper APIs, macros, global translator state, and instruction-family decoders defined in earlier chunks of the same file.

## Local APIs and Decoder Helpers

### VSX opcode table and normalization

- `vsx_xx2[]` tail and `vsx_xx3[]` map normalized VSX extended opcodes to mnemonic strings. The arrays are required to remain sorted because later binary searches assume sorted order.
- `VSX_XX2_LEN` and `VSX_XX3_LEN` compute table lengths.
- `findVSXextOpCode_xx2(UInt opcode)` and `findVSXextOpCode_xx3(UInt opcode)` perform binary search over those tables and return either a table index or `-1`.
- `get_VSX60_opc2(UInt opc2_full, UInt theInstr)` normalizes the 10-bit VSX opcode field for primary opcode `0x3C` instructions. It applies several opcode masks for XX2, XX3, and XX4 forms, handles special encodings such as `xsiexpdp`, vector compare forms with record bits, `xxsldwi`, `xxpermdi`, `xvtstdcsp`, `xvtstdcdp`, and `xxsel`, then panics if no normalized opcode can be derived.

### Vector double extract helper

`dis_vec_extract_insert(UInt prefix, UInt theInstr)` decodes ISA 3.1 vector extract-from-double-vector instructions selected by low 6 opcode bits:

- `0x18/0x19`: `vextdubvlx`, `vextdubvrx`
- `0x1A/0x1B`: `vextduhvlx`, `vextduhvrx`
- `0x1C/0x1D`: `vextduwvlx`, `vextduwvrx`
- `0x1E/0x1F`: `vextddvlx`, `vextddvrx`

The function:

- Extracts `VRT`, `VRA`, `VRB`, and a GPR index register from VA-form fields.
- Converts vector register numbers to VSR addresses by adding 32.
- Reads `vA` and `vB` using `getVSReg`.
- Masks the GPR byte index with `0x1F`, treating `vA|vB` as a 32-byte source.
- For left-indexed operations, converts to right-index ordering by subtracting from `31`.
- Builds a byte/halfword/word/doubleword result with repeated `extractBytefromV256`, shifts, and ORs.
- Writes the result as the high 64 bits of a V128 destination via `putVSReg(vT_addr, Iop_64HLtoV128(res_tmp, 0))`.

### String isolate and clear helpers

`dis_string_isolate(UInt prefix, UInt theInstr)` handles:

- `vstribl[.]`, `vstribr[.]`: isolate a byte string up to the first zero byte from left or right.
- `vstrihl[.]`, `vstrihr[.]`: same concept for halfword elements.
- `vclrlb`, `vclrrb`: clear bytes from the left or right according to a GPR count.

The implementation builds an all-ones V128 mask, locates the first zero element through `locate_vector_ele_eq`, computes a shift count, masks the source vector, and optionally writes condition register field 6 when the record bit is set. For `vclrlb/vclrrb`, it treats the instruction's `vB_addr` field as a GPR, builds a shift amount from `16 - rB`, handles `rB > 16` with an all-zero result mask, and stores the result with `putVReg`.

### Test least significant bits by byte

`dis_test_LSB_by_bit(UInt prefix, UInt theInstr)` recognizes exactly `xvtlsbb BF,vB` by checking primary opcode `0x3C`, secondary pattern `0x1DB`, and instruction selector `2`. It:

- Reads a full VSR with `getVSReg`.
- Iterates over 16 byte lanes.
- Extracts each byte LSB.
- Accumulates `all_true` and `all_false` I1 chains.
- Stores the condition result into the requested CR field with bit 3 set for all LSBs true and bit 1 set for all LSBs false.

### VSX accumulator and matrix prefix helper

`dis_vsx_accumulator_prefix(UInt prefix, UInt theInstr, const VexAbiInfo* vbi, Bool ACC_mapped_on_VSR)` dispatches ISA 3.1 MMA/accumulator operations. It covers three broad instruction groups:

- Non-prefixed primary opcode `0x3B` matrix GER operations: `xvi4ger8`, `xvi8ger4`, `xvi16ger2*`, `xvf16ger2*`, `xvbf16ger2*`, `xvf32ger*`, and `xvf64ger*`.
- Prefixed primary opcode `0x3B` `pmx...` matrix forms, using mask fields from the prefix word and forwarding a combined operation code to matrix helpers.
- Non-prefixed primary opcode `0x1F`, opcode `0xB1` accumulator moves/control: `xxmfacc`, `xxsetaccz`, and `xxmtacc`.

For most matrix instructions it calls `vsx_matrix_ger`. For 64-bit floating-point matrix forms it calls `vsx_matrix_64bit_float_ger`, passing `rA` and `rA+1` as source VSRs. Accumulator state is read or written through `getACC` and `putACC`; this chunk sets `ACC_mapped_on_VSR` to `True` in `disInstr_PPC_WRK`, so accumulator storage is currently modeled through VSRs.

### PVC generation helper

`dis_vector_generate_pvc_from_mask(UInt prefix, UInt theInstr, const VexAbiInfo* vbi)` decodes:

- `xxgenpcvbm`
- `xxgenpcvhm`
- `xxgenpcvwm`
- `xxgenpcvdm`

It extracts a target extended VSX register, source vector register, and immediate field, then delegates to `vector_gen_pvc_mask`, which is noted to use a dirty helper and write the target register itself.

### Copy/paste/cpabort helper

`dis_copy_paste(UInt prefix, UInt theInstr, const VexAbiInfo* vbi)` implements ISA 3.0 64-bit-only `copy`, `paste.`, and `cpabort`:

- Requires no prefix through `PREFIX_CHECK`.
- Computes the effective address with `ea_rAor0_idxd`.
- Panics if reached in non-64-bit mode.
- Maps decoded instructions to `COPY_INST`, `PASTE_INST`, or `CPABORT_INST`.
- Calls `copy_paste_abort_dirty_helper` through `unsafeIRDirty_1_N`.
- For `copy`, marks a 128-byte `Ifx_Read` memory effect; for `paste.`, marks `Ifx_Write`; for `cpabort`, no memory effect is declared.
- Inserts a synthetic `IRStmt_Exit` guarded by impossible upper return bits to force Memcheck to check definedness of the helper return path.
- For `paste.`, updates CR0: bit 0 from `XER_OV`, bits 3:1 from the helper-returned CR0 subset.

### Prefixed nop helper

`dis_nop_prefix(UInt prefix, UInt theInstr)` recognizes valid `pnop` prefixed instructions:

- Prefix must be present.
- Prefix bits `[6:7]` must be `3`.
- Prefix bits `[8:11]` and `[14:31]` must be zero.
- Suffix must not be a branch instruction.

It returns `True` for valid `pnop`, `PREFIX_NOP_INVALID` for invalid branch suffix, and `False` for non-pnop.

### DARN helper

`dis_darn(UInt prefix, UInt theInstr, const VexAbiInfo* vbi)` decodes ISA 3.0 `darn rD,L`:

- Rejects prefixed form via `PREFIX_CHECK`.
- Rejects reserved `L == 3`.
- Calls `darn_dirty_helper` with the `L` selector.
- Writes the returned 64-bit random value to the destination GPR.

## Top-Level Control Flow

### Exported wrapper: `disInstr_PPC`

`disInstr_PPC(...)` is the external translator entry point for one PPC instruction. It:

- Asserts architecture is `VexArchPPC32` or `VexArchPPC64`.
- Sets global translator state: `mode64`, `guest_code`, `irsb`, `host_endness`, `guest_CIA_curr_instr`, and `guest_CIA_bbstart`.
- Rejects 32-bit little-endian guest mode early.
- Checks that guest hardware capability flags are from the correct PPC32/PPC64 namespace.
- Calls `disInstr_PPC_WRK(delta, archinfo, abiinfo, sigill_diag_IN)` and returns its `DisResult`.

### Worker initialization

`disInstr_PPC_WRK(...)` sets local decode flags from `archinfo->hwcaps`:

- PPC64 always enables base floating point and may enable V, FX, GX, VX, DFP, ISA 2.07, ISA 3.0, ISA 3.1, and `scv`.
- PPC32 conditionally enables F/V/FX/GX/VX/DFP/ISA 2.07/ISA 3.0, but not ISA 3.1 or `scv`.
- Global `OV32_CA32_supported` is set from ISA 3.0 support.
- `ACC_mapped_on_VSR` is hardcoded `True`, with comments explaining that a future ISA could use a separate accumulator file.

The function initializes `DisResult` as `Dis_Continue`, fetches a 4-byte instruction using `getUIntPPCendianly`, resets `prefix`, and emits the starting address via `DIP`.

### Special Valgrind instruction preamble

Before normal decode, the worker recognizes Valgrind's 16-byte special-instruction preamble and a fifth word selector. Supported forms include:

- Client request: stops with `Ijk_ClientReq`.
- `guest_NRADDR`: writes `OFFB_NRADDR` into GPR3.
- Branch-and-link-to-noredir via r12 on little-endian hosts or r11 on big-endian hosts, stopping with `Ijk_NoRedir`.
- `guest_NRADDR_GPR2`: writes `OFFB_NRADDR_GPR2` into GPR3.
- IR injection: calls `vex_inject_ir`, marks current instruction for invalidation, and stops with `Ijk_InvalICache`.

These pseudo-instructions consume 20 bytes by advancing `delta` and setting `dres.len` or relying on the success path's 20-byte assertion.

### Prefix handling

If the first fetched word is a prefix word:

- Instruction size becomes `PREFIX_INST_SIZE` (8).
- The first word is saved as `prefix`.
- The next 4 bytes become `theInstr`.
- `dis_nop_prefix` is tried before normal suffix decoding.

After this, `opc1`, `opc2`, and `is_prefix` are computed from the suffix instruction and `prefix`.

### Primary opcode dispatch

The central switch on `opc1` maps primary opcodes to helper decoders. Each case checks architecture mode and capability flags, calls a more specific `dis_*` decoder, then jumps to `decode_success`, `decode_failure`, or one of the capability diagnostics.

Major groups covered in this chunk include:

- Integer arithmetic, compare, logical, rotate, shift, multiply-add, modulo, parity, byte reverse, byte compare, boolean set, logical-mask-bit, and PC-relative operations.
- Integer loads/stores, including prefixed load/store variants, DS-form 64-bit loads/stores, string load/store, load/store multiple, byte-reversed load/store, 128-bit load/store, and paired vector forms.
- Branch, system call/linkage, trap, memory synchronization, processor control, cache management, and transactional memory.
- Floating-point load/store, pair load/store, arithmetic, multiply-add, compare, tests, rounding/conversion, move, merge, FPSCR control, DFP scalar and quad instructions, and VSX scalar quad-precision instructions.
- VSX primary `0x3C` non-load/store operations, using `get_VSX60_opc2` to normalize extended opcodes and dispatch to VSX permute, compare, logic, scalar misc, scalar/vector arithmetic, conversion, vector compare, and vector misc decoders.
- AltiVec primary `0x04` operations, including vector arithmetic, polynomial multiply, shifts, logic, rotate, processor control, extract/insert element, floating-point arithmetic/conversion/compare, merge/splat/pack/unpack, crypto/hash, count/popcount/transpose, mask/bit operations, quadword arithmetic, BCD, string isolate/clear, and ISA 3.1 VSR byte-mask operations.
- ISA 3.0/3.1 special helpers local to this chunk: `darn`, `copy/paste/cpabort`, vector double extract, PVC generation, accumulator/matrix operations, `xvtlsbb`, and `pnop`.

### Decode exits

Capability failure labels (`decode_noF`, `decode_noV`, `decode_noVX`, `decode_noFX`, `decode_noGX`, `decode_noDFP`, `decode_noP8`, `decode_noP9`, `decode_noIsa3_1`) assert the corresponding capability is absent, optionally print a diagnostic, and fall into `not_supported`.

`decode_failure` recomputes `opc1` and low 11-bit secondary opcode, optionally reports an unhandled prefixed or word instruction, then falls into `not_supported`.

`not_supported` restores `PPC_GST_CIA` to `guest_CIA_curr_instr`, returns length `0`, stops translation with `Dis_StopHere`, and sets `Ijk_NoDecode`.

`decode_success` updates CIA by `inst_size` for continuing instructions, leaves CIA alone for stop-here cases, prints a trailing newline, and fills `dres.len` with `inst_size` unless a 20-byte special instruction already set the length.

## State and Side Effects

Global state read or written in this chunk:

- `mode64`: set in `disInstr_PPC`, consumed throughout decode for type and instruction availability.
- `guest_code`: set in `disInstr_PPC`, read by `disInstr_PPC_WRK` for instruction fetch and special preamble checks.
- `irsb`: set in `disInstr_PPC`, used indirectly by all IR construction helpers.
- `host_endness`: set in `disInstr_PPC`, used for special branch-to-noredir and IR injection behavior.
- `guest_CIA_curr_instr` and `guest_CIA_bbstart`: set from `guest_IP` and `delta`, then used for CIA updates, special instruction lengths, exits, and no-decode recovery.
- `OV32_CA32_supported`: updated per instruction from ISA 3.0 support.

Guest state written directly in this chunk includes:

- GPRs via `putIReg`, especially special preambles and `darn`.
- VSR/vector registers via `putVSReg` and `putVReg`.
- ACC state via `putACC` and `getACC`-to-`putVSReg` transfers.
- CIA via `putGST(PPC_GST_CIA, ...)`.
- LR via `putGST(PPC_GST_LR, ...)` for no-redirection call pseudo-instruction.
- CR/FPSCR fields through `putGST_field`, `putCR0`, and `putCR321`.
- Cache-invalidation metadata through `OFFB_CMSTART` and `OFFB_CMLEN` in the IR injection special instruction.

Dirty helpers used in this chunk:

- `copy_paste_abort_dirty_helper`
- `darn_dirty_helper`
- Matrix and PVC helpers reached through earlier wrappers: `vsx_matrix_ger`, `vsx_matrix_64bit_float_ger`, and `vector_gen_pvc_mask`

Memory effects are explicit for copy/paste helper calls and implicit in many family decoders called from the main switch.

## Dependencies Visible in This Chunk

Earlier-in-file dependencies:

- Bitfield and instruction helpers: `IFIELD`, `ifieldOPC`, `ifieldOPClo*`, `ifieldReg*`, `PrefixType`, `prefix_instruction`, `WORD_INST_SIZE`, `PREFIX_INST_SIZE`, `pType*`, `PREFIX_CHECK`, `ISA_3_1_PREFIX_CHECK`, `PREFIX_NOP_INVALID`.
- IR construction helpers: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU*`, `unop`, `binop`, `IRExpr_ITE`, `unsafeIRDirty_1_N`, `mkIRExprVec_*`.
- Guest state helpers: `getIReg`, `putIReg`, `getVReg`, `putVReg`, `getVSReg`, `putVSReg`, `getACC`, `putACC`, `putGST`, `putGST_field`, `putCR0`, `putCR321`, `getCRbit`, `getXER_OV`, `getXER_SO`.
- Vector helpers: `extractBytefromV256`, `locate_vector_ele_eq`, `vector_gen_pvc_mask`, `vsx_matrix_ger`, `vsx_matrix_64bit_float_ger`.
- Effective address and helper ABI utilities: `ea_rAor0_idxd`, `fnptr_to_fnentry`.
- Many instruction-family decoders: `dis_int_*`, `dis_fp_*`, `dis_dfp_*`, `dis_vx*`, `dis_av_*`, `dis_branch`, `dis_syslink`, `dis_trap`, `dis_memsync`, `dis_proc_ctl`, `dis_cache_manage`, `dis_transactional_memory`, and others.

External/VEX dependencies:

- `IRSB`, `IRType`, `IRTemp`, `IRExpr`, `IRDirty`, `DisResult`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `VexArch`.
- `VEX_HWCAPS_PPC*` flags and PPC guest-state offsets/macros.
- IR ops such as `Iop_64HLtoV128`, `Iop_ShlV128`, `Iop_ShrV128`, `Iop_AndV128`, `Iop_And64`, `Iop_Cmp*`, and conversion ops.
- Jump kinds including `Ijk_NoDecode`, `Ijk_ClientReq`, `Ijk_NoRedir`, `Ijk_InvalICache`, `Ijk_SigTRAP`, and `Ijk_Boring`.

## Risks and Edge Cases

- `get_VSX60_opc2` calls `vpanic` for unknown normalized VSX opcodes. Because it is used during normal opcode `0x3C` decode, an incorrect table/mask classification can turn an otherwise graceful `NoDecode` into a hard translator panic.
- The VSX opcode arrays must stay sorted. The code comments mention this, but no local assertion verifies it.
- Line 33967 comment says "opcocde"; harmless, but it is documenting a correctness-critical sort invariant.
- `dis_vec_extract_insert` creates and assigns `rC`, but later recomputes `getIReg(rC_addr)` directly for `byte_index`; the `rC` temp is unused.
- `dis_vec_extract_insert` left-indexed multi-byte cases subtract additional byte offsets after converting `31 - byte_index`. If `byte_index` is near the left/right boundary, the intermediate unsigned indexes can underflow. This may be intentional wrapping semantics through `extractBytefromV256`, but the chunk does not document that invariant locally.
- `dis_vec_extract_insert` prints raw vector registers for the first `vextdubvlx` DIP line and VSR-addressed registers for the other cases. If `DIP` output is meant to show architectural vector register numbers, this is inconsistent.
- `dis_string_isolate` writes CR field 6 when `Rc` is set. The `vclrlb/vclrrb` cases do not assign `cc`; this relies on those encodings not using record form or on reserved bits being rejected elsewhere. That dependency is not evident inside the helper.
- In opcode `0x3E`, `UChar b1_0 = IFIELD(theInstr, 2, 0);` appears suspicious because other code uses `IFIELD(theInstr, 0, 2)` to read bits `[30:31]`. If `IFIELD` expects `(start,width)`, width zero means this test may always be zero or otherwise depend on macro behavior. This affects `std/stdu/stq` dispatch.
- In opcode `0x1F`, `setbc/setbcr/setnbc/setnbcr` uses `if (!allow_isa_3_0) goto decode_noIsa3_1;`, so the diagnostic label says Power10/ISA 3.1 even though the checked capability is ISA 3.0. This looks like a likely copy/paste diagnostic bug.
- Several prefixed forms are gated by `ISA_3_1_PREFIX_CHECK`, but not all cases that call prefix-capable helpers visibly check `allow_isa_3_1` in the same branch. Some correctness is delegated to helper decoders.
- `dis_copy_paste` panics if reached in non-64-bit mode even though callers check `mode64`; this is defensive but could convert a future misroute into a hard failure.
- The synthetic `IRStmt_Exit` in `dis_copy_paste` is intentionally not expected to execute. It is subtle and tied to Memcheck definedness behavior; optimization or helper contract changes could break the diagnostic hack.
- `dis_transactional_memory` is passed `getUIntPPCendianly(&guest_code[delta + 4])`, so it peeks at the following instruction word. This assumes enough bytes are available in the translation buffer and that transactional-memory decoding owns that lookahead.
- The 20-byte special instruction path relies on `decode_success` accepting only `dres.len == 0` or `dres.len == 20`. Any future special form with a different synthetic length would trip the assertion.
- 32-bit little-endian PPC is rejected outright in `disInstr_PPC`. That is a deliberate architecture limitation but important for callers.

## Unresolved Cross-Chunk References

- Full definitions for the beginning of `vsx_xx2[]` and all constants such as `XVI4GER8`, `XVF64GERNN`, `MATRIX_*`, `COPY_INST`, `PASTE_INST`, and `CPABORT_INST` are outside this chunk.
- Semantics of `extractBytefromV256`, especially index wrapping/out-of-range behavior, are needed to validate vector double extract boundary cases.
- `locate_vector_ele_eq` behavior is needed to confirm whether string isolate returns `max elements` exactly as assumed by this helper and how right-indexed element positions are numbered.
- `putACC/getACC` and the earlier ACC guest-state mapping determine whether `ACC_mapped_on_VSR=True` fully aliases accumulator and VSR state as ISA 3.1 expects.
- The family decoders called from `disInstr_PPC_WRK` own most actual IR generation; this chunk mainly routes to them. Per-instruction side effects for most opcodes must be researched in their defining chunks.
- Prefix validation details are split between this switch, `PrefixType`, `prefix_instruction`, `PREFIX_CHECK`, `ISA_3_1_PREFIX_CHECK`, and each prefix-capable family decoder.
- Dirty helper implementations for copy/paste, DARN, PVC generation, and matrix GER operations are not in this chunk; their host feature assumptions and memory/state effects must be checked separately.
- The exact `IFIELD` macro signature is outside the chunk and is necessary to confirm the suspicious `IFIELD(theInstr, 2, 0)` use in the `0x3E` primary opcode case.


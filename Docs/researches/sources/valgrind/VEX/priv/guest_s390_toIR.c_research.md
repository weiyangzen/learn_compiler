# Research: sources/valgrind/VEX/priv/guest_s390_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d856eaccbca4_0001: lines 1-9393
- chunk_9bcbddc33b4b_0002: lines 9394-18288
- chunk_8ffc1c75441e_0003: lines 18289-20808

## Synthesized Findings

### chunk_d856eaccbca4_0001 lines 1-9393

# Chunk Research: chunk_d856eaccbca4_0001

Source: `sources/valgrind/VEX/priv/guest_s390_toIR.c`
Line range: 1-9393

## Scope

This chunk covers the beginning of the s390x guest-to-IR translator through the integer subtract-with-borrow family. It includes file-level state, instruction-field extractors, IR construction helpers, condition-code thunk helpers, guest register accessors, vector register utility routines, rounding-mode helpers, instruction-format dispatch wrappers, and many scalar integer/control-flow opcode IR generators from `s390_irgen_AR` through the start of `s390_irgen_SLBG`. The main decode tables, top-level translator entry point, later integer instructions, floating-point/vector opcode generators, string/storage helpers, and special-instruction decoding are outside this line range.

## APIs And Entry Points Visible In This Chunk

- Forward declarations: `s390_decode_and_irgen`, `s390_irgen_xonc`, and `s390_irgen_CLC_EX` are declared but not defined in this chunk.
- IR construction API: `stmt`, `newTemp`, `mkexpr`, `mkaddr_expr`, `assign`, `put_IA`, `mktemp`, `unop`, `binop`, `triop`, `qop`, `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkV128`, `mkF32i`, `mkF64i`, `mkite`, `store`, and `load`.
- Block termination/control helpers: `call_function`, `return_from_function`, `if_condition_goto_computed`, `if_condition_goto`, `always_goto`, `system_call`, `extension`, `iterate_if`, `iterate`, `next_insn_if`, `restart_if`, `yield_if`, `s390_insn_assert`, and `is_specification_exception`.
- Condition-code API: `s390_cc_thunk_fill`, `s390_cc_widen`, thunk writers for one/two/three integer operands and floating/decimal operands, `s390_cc_set`, `s390_cc_set_val`, `s390_call_calculate_cc`, `s390_call_calculate_icc`, and `s390_call_calculate_cond`.
- Guest state access API: accessors for access registers, FPR/DPR pairs, GPR subfields, `guest_counter`, `guest_fpc`, and VR subfields. These hide `S390X_GUEST_OFFSET` layout details and enforce IR type assertions on writes.
- Vector utility API: helpers for `V128` lane type selection, lane fill/unpack, comparisons, arithmetic, multiply/widen/high multiply, carry calculation, indexed VR loads/stores, RXB-based VR index extension, partial vector load/store with length, and block-boundary counts.
- Instruction-format wrappers: `s390_format_*` routines decode operands/addressing for RIS/RRS/RS/RSY/RX/RXY/S/SI/SS/SIL and many vector formats, then call per-opcode `irgen` callbacks.
- Opcode IR generators: many `s390_irgen_*` functions for add, logical, branches, compare/compare-and-branch/trap, access register copy, loads, stores, atomics, multiply, OR/XOR/AND, prefetch no-ops, PFPO, rotate/insert, shifts, and signed/unsigned subtract.

## Control Flow

The chunk is structured as a library used by later decode logic. Format handlers compute operands and call opcode-specific IR generators; opcode generators emit VEX IR into global `irsb`.

Most normal arithmetic/logical instructions follow this pattern:

1. Allocate temps with `newTemp`.
2. Read operands from guest state or memory using `get_*` and `load`.
3. Build an IR expression using VEX `IROp` operations.
4. Update the condition-code thunk when the s390 instruction sets CC.
5. Write the result back with `put_*` or `store`.

Control-transfer helpers update `guest_IA` and `dis_res` to end the IRSB. Conditional branches with known targets emit an `IRStmt_Exit` to the branch target, then set fallthrough `guest_IA` to `guest_IA_next_instr`. Conditional branches with computed targets invert the condition for a side exit to the next instruction, then put the computed target into `guest_IA` and stop the block.

The format wrappers are the bridge between decoded instruction overlays and opcode generators. They extract fields with macros or bit shifts, sign-extend extended displacements where needed, compute base/index/displacement effective addresses, perform vector-facility checks for vector formats, and pass normalized operands to callback functions.

Some opcode families have more specialized control flow:

- Conditional load/store format `s390_format_RSYcond` and `s390_irgen_LOCR`/`LOCGR` use `next_insn_if` to skip the operation when the current CC does not satisfy the mask.
- Compare-and-branch/jump helpers call `s390_call_calculate_icc` directly instead of first updating the global CC thunk.
- Compare-and-trap helpers emit `Ijk_SigFPE` exits via `s390_trap_on_condition`.
- Atomic load-and-op helpers model native atomic memory update with `IRStmt_CAS`; failed CAS exits with `Ijk_Yield` to retry later.
- Vector partial store with length uses `guest_counter` and `iterate_if` to emit one byte per iteration and restart until the capped length is complete.
- `PFPO` emits a validity-test fast path, a helper call to validate function code, then a sequence of conversion blocks each guarded by `next_insn_if(fn == code)`.

## State

File-level translator state:

- `irsb`: current IR superblock being appended to.
- `guest_IA_curr_instr`, `guest_IA_next_instr`, and `guest_IA_rel_base`: current, next, and relative-base instruction addresses.
- `dis_res`: current `DisResult`, mutated by helpers that stop the block.
- `sigill_diag`: diagnostic flag, visible here but not used in this chunk.
- `last_execute_target`: global execute-target cache initialized to `Invalid_execute_target`; only declared in this chunk.

Guest architectural state touched here:

- `guest_IA`, `guest_SYSNO`, and `guest_EMNOTE`.
- Condition-code thunk fields `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`.
- GPRs `guest_r0` through `guest_r15`, including byte/halfword/word/doubleword views using big-endian offsets.
- Access registers `guest_a0` through `guest_a15`.
- Vector registers `guest_v0` through `guest_v31`; FPRs/DPRs are mapped onto the first doubleword/word of VRs.
- `guest_counter`, used for iterative string/vector-like operations.
- `guest_fpc`, used for binary and decimal floating-point rounding mode extraction.

Condition-code state is lazy: most instructions write an operation code plus dependencies into the thunk rather than materializing CC immediately. Branches, add-with-carry, subtract-with-borrow, and condition checks call `s390_calculate_cc` or `s390_calculate_cond` C helpers through VEX CCalls.

## Dependencies

Internal headers supply core types and helper declarations:

- `libvex_basictypes.h`, `libvex_ir.h`, and `libvex_emnote.h` for VEX IR types, statements, expressions, jump kinds, and emulation notes.
- `libvex_s390x_common.h` and `guest_s390_defs.h` for s390 guest state layout and translator prototypes.
- `guest_generic_bb_to_IR.h` for `DisResult`.
- `s390_defs.h` for rounding-mode and PFPO constants.
- `host_s390_defs.h` for `s390_host_has_vx`.
- `main_util.h` and `main_globals.h` for assertions, panics, tracing globals.

Runtime/helper dependencies visible but defined elsewhere include:

- `s390_calculate_cc` and `s390_calculate_cond`, called by condition-code CCalls.
- `s390_do_pfpo`, called to validate/test PFPO function support.
- VEX IR builders such as `addStmtToIRSB`, `newIRTemp`, `IRStmt_*`, `IRExpr_*`, `IRConst_*`, `mkIRExprCCall`, `mkIRExprVec_*`, `mkIRCAS`, `typeOfIRExpr`, and `typeOfIRTemp`.
- Numerous `IROp` operations for integer, floating, decimal, and vector computation.

## Opcode Families Covered

- Add signed/unsigned: register, memory, immediate, high-half, `*K`, add-with-carry, add logical immediate/storage variants.
- Logical AND/XOR/OR and complements: register, memory, immediate, high/low-half immediate, and `*K` three-register forms.
- Branch and call/return: `BAS*`, `BC*`, `BCR`, `BCT*`, `BXH/BXLE`, `BR*`, relative and computed targets.
- Compare: signed/unsigned register, memory, immediate, relative, branch-on-compare, jump-on-compare, compare logical under mask, compare-and-trap.
- Load/store: byte/halfword/word/doubleword sign-extended and zero-extended loads, address loads, load-and-test, load negative/positive/complement, load reversed, load/store pair, immediate moves, masked insert/store, conditional load/store.
- Atomics: load-and-add/logical families implemented through CAS loops.
- Multiply: signed and unsigned 32x32 to 64, 64x64 to 128, single-result multiply, and CC-setting multiply variants.
- Prefetch: `PFD` and `PFDRL` intentionally no-op.
- PFPO: floating/decimal conversion dispatcher with many conversions and CC thunk updates.
- Rotate/insert/shift: rotate left, rotate/select/insert selected bits, arithmetic/logical shifts including double-register variants.
- Subtract: signed/unsigned register, memory, immediate and three-register forms, ending inside subtract-logical-with-borrow.

## Risks And Edge Cases

- The requested line range ends inside `s390_irgen_SLBG`; the function has emitted the condition-code thunk but not the final destination write within this chunk. The writeback and any following opcode generators must be checked in the next chunk.
- All memory access uses `Iend_BE`; any new helper must preserve big-endian guest layout and the offset conventions used by byte/halfword accessors.
- Several instructions rely on `s390_insn_assert` to turn invalid register-pair encodings into `Ijk_NoDecode`. Callers must stop processing after this, using `is_specification_exception` where needed.
- Branch helpers mutate `dis_res`; using them inside format wrappers that expect `Dis_Continue` can create subtle block termination bugs.
- Lazy CC thunk correctness is central. Wrong signedness, width, dependency extension, or missing `NDEP` dependency can break later branches and Memcheck definedness behavior.
- Add-with-carry/subtract-with-borrow derive carry/borrow from `s390_call_calculate_cc`; this assumes the previous CC thunk still represents the architecturally preceding instruction.
- Atomic load-and-op IR intentionally approximates native behavior with a CAS loop and can expose extra memory accesses to instrumentation.
- Shift and rotate helpers commonly mask shift counts with 63 even for 32-bit operations; this reflects s390 semantics but is easy to misread as a VEX shift-width mistake.
- Vector format wrappers hard-fail with `EmFail_S390X_vx` when `s390_host_has_vx` is false. That host-feature dependency affects all vector opcodes decoded through these wrappers.
- `PFPO` is large and branchy: it validates via helper, writes GR1 as zero for modeled no-exception cases, and relies on `next_insn_if` guards after each conversion. Any missed guard would allow later conversions to overwrite earlier results.
- Masked compare/insert/store routines use local byte counters and selected GPR byte views. Off-by-one or wrong high/low-half accessor use would silently change architectural byte order.

## Unresolved Cross-Chunk References

- Definitions and callers of `s390_decode_and_irgen`, `s390_irgen_xonc`, and `s390_irgen_CLC_EX` are outside this chunk.
- The main decode tables and the top-level exported translator function are outside this chunk, so the exact mapping from opcodes/formats to these helpers is unresolved here.
- `last_execute_target` and `guest_IA_rel_base` are declared here but their update/use sites are later.
- Later scalar opcode generators, floating-point/vector opcode implementations, string/memory instructions, special-instruction handling, and final `DisResult` construction are outside this chunk.
- External helper semantics for `s390_calculate_cc`, `s390_calculate_cond`, and `s390_do_pfpo` must be read in their defining files to validate condition-code and PFPO behavior fully.


### chunk_9bcbddc33b4b_0002 lines 9394-18288

# Chunk Research: chunk_9bcbddc33b4b_0002

Source: `sources/valgrind/VEX/priv/guest_s390_toIR.c`
Line range: 9394-18288

## Scope

This chunk is the middle-late body of the s390x guest-to-IR translator. It defines many `static` IR generation helpers for scalar, floating-point, decimal-floating-point, string, atomic, vector, crypto/facility, and special pseudo-instruction lowering. The chunk ends inside the two-byte decoder, immediately after it begins dispatching opcode `0x0e` to `s390_irgen_MVCL`.

## APIs and Entry Points

The public surface in this chunk is internal to the translator: each `s390_irgen_*` function lowers one s390x instruction or a small instruction family into VEX IR using shared builder helpers such as `newTemp`, `assign`, `mkexpr`, `load`, `store`, `binop`, `unop`, `triop`, `qop`, `stmt`, `IRStmt_Dirty`, `put_*`, and `get_*`.

Major scalar and control helpers include:

- `s390_irgen_SVC`, `s390_irgen_IPM`, and special-op handlers `s390_irgen_client_request`, `s390_irgen_guest_NRADDR`, `s390_irgen_call_noredir`, `s390_irgen_inject_ir`.
- Test-under-mask helpers `s390_irgen_TM`, `s390_irgen_TMY`, `s390_irgen_TMHH`, `s390_irgen_TMHL`, `s390_irgen_TMLH`, `s390_irgen_TMLL`.
- Multiple-register load/store helpers for GPRs and access registers: `LM`, `LMY`, `LMH`, `LMG`, `STM`, `STMY`, `STMH`, `STMG`, `LAM`, `LAMY`, `STAM`, `STAMY`.
- Divide helpers `s390_irgen_divide_64to32`, `s390_irgen_divide_128to64`, `s390_irgen_divide_64to64` plus instruction wrappers `DR`, `D`, `DLR`, `DL`, `DLG`, `DLGR`, `DSGR`, `DSG`, `DSGFR`, `DSGF`.
- Atomic compare-and-swap helpers `s390_irgen_cas_32`, `CS`, `CSY`, `CSG`, `s390_irgen_cdas_32`, `CDS`, `CDSY`, `CDSG`.
- Bit and address helpers `FLOGR`, `POPCNT`, `CLZG`, `CTZG`, `BEXTG`, `BDEPG`, and indexed-address family `LXAB/LXAH/LXAF/LXAG/LXAQ/LLXAB/LLXAH/LLXAF/LLXAG/LLXAQ`.

Floating-point helper families include:

- FPC and FPR movement/control: `EFPC`, `SFPC`, `LFPC`, `STFPC`, `SRNM`, `SRNMB`, `SRNMT`, `LER/LDR/LDER/LXR`, `LE/LD/LDE/LEY/LDY`, zero/load/store variants.
- BFP scalar arithmetic, compare, sign, conversion, and rounding helpers for 32/64/128-bit formats. Examples: `AEBR/ADBR/AEB/ADB`, `SEBR/SDBR/SEB/SDB`, `DEBR/DDBR/DEB/DDB`, `MEEBR/MDBR/MEEB/MDB`, `AXBR/DXBR/MXBR/SXBR`, `CxBR/CxB`, `FIEBRA/FIDBRA/FIXBRA`, integer-to-float and float-to-integer conversion families, `TCEB/TCDB/TCXB`, `LDGR/LGDR`, `CPSDR`, `CVB/CVBY/CVD/CVDY`.
- DFP arithmetic/comparison/conversion/test helpers for D32/D64/D128, including `ADTRA/AXTRA`, `CDTR/CXTR`, `DDTRA/DXTRA`, `MDTRA/MXTRA`, `SDTRA/SXTRA`, `QADTR/QAXTR`, significance rounding, exponent/significand extract/insert, length conversions, and DFP test-data-class/group functions.

String and memory movement helpers include:

- Fixed/execute-form string helpers: `CLC`, `CLC_EX`, `MVC`, `MVC_EX`, `MVCIN`, `MVCIN_EX`, `XC`, `XC_EX`, `NC`, `NC_EX`, `OC`, `OC_EX`, `TR`, `TR_EX`, and optimized same-location zeroing `XC_sameloc`.
- Long/extended string instructions: `CLCL`, `CLCLE`, `MVCL`, `MVCLE`, `MVST`, `SRST`, `CLST`, `MVCRL`, `CKSM`.
- Execute support: `s390_irgen_EX_SS`, `s390_irgen_EX`, `s390_irgen_EXRL`.
- Translation/Unicode helpers: `TROO`, `TRTO`, `TROT`, `TRTT`, `TRE`, `CU12`, `CU14`, `CU21`, `CU24`, `CU41`, `CU42`, and CCall wrappers around `s390_do_cu*` helpers.

Vector helpers form the largest API group:

- Basic vector load/store/element operations: `VL`, `VLR`, `VST`, `VLREP`, `VLE*`, `VLEI*`, `VLGV`, `VLVG`, `VLVGP`, `VLM`, `VSTM`, `VLL`, `VSTL`, `VLBB`, `VLRL/VLRLR`, `VSTRL/VSTRLR`, `VGEF/VGEG`, `VSCEF/VSCEG`, `VSTEB/VSTEH/VSTEF/VSTEG`.
- Vector permutation/packing/unpacking/selecting: `VGBM`, `VGM`, `VLLEZ`, `VMRH/VMRL`, `VPK`, `VPKS`, `VPKLS`, `VPERM`, `VPDI`, `VSEG`, `VUP*`, `VREP`, `VREPI`, `VSEL`, `VBLEND`, `VGEM`.
- Vector integer/logical/arithmetic/compare/shift families: `VX/VN/VO/VOC/VNN/VNO/VNX/VNC`, `VA/VS`, `VMX/VMXL/VMN/VMNL`, `VAVG/VAVGL`, `VLC/VLP`, `VCEQ/VCH/VCHL`, `VCLZ/VCTZ/VPOPCT`, `VML/VMLH/VMH/VMO/VMLO`, `VES*`, `VERLL*`, `VSL/VSRL/VSRA`, `VERIM`, `VEC/VECL`, `VSLB/VSRLB/VSRAB`, `VSLDB/VSLD/VSRD`, widening multiply-add families, `VSUM/VSUMG/VSUMQ`, `VTM`, `VAC/VACC/VACCC`, `VSBI/VSCBI/VSBCBI`, `VCKSM`, `VEVAL`, and vector division/remainder `VD/VDL/VR/VRL`.
- Vector string and search helpers: shared `s390_irgen_VStrX` for `VSTRC`, `VFAE`, `VFEE`, plus `VFENE`, `VISTR`, `VSTRS`.
- Vector floating-point helpers: `s390_vector_fp_convert`, `s390x_vec_fp_binary_op`, `s390x_vec_fp_unary_op`, `s390_vector_fp_mulAddOrSub`, and wrappers for conversion, rounding, sign operations, add/sub/mul/div/sqrt, fused multiply-add/subtract, scalar compare `WFC/WFK`, vector compare `VFCE/VFCH/VFCHE`, test data class immediate `VFTCI`, and min/max `VFMIN/VFMAX`.
- Vector enhanced/NNPA byte-order and conversion helpers: `s390_byteswap_elements`, `s390_reverse_elements`, `VLBR`, `VSTBR`, `VLER`, `VSTER`, `s390_insert_byteswapped`, `VLEBRH/F/G`, `VLBRREP`, `VLLEBRZ`, `VSTEBRH/F/G`, `VCNF`, `VCLFNH`, `VCFN`, `VCLFNL`, `VCRNF`, and shared dirty-helper wrapper `s390_irgen_VCxx`.

Facility/extension wrappers in this range include `STFLE`, `PRNO`, `DFLTCC`, `NNPA`, crypto/MSA instructions `KM`, `KMC`, `KIMD`, `KLMD`, `KMAC`, `PCC`, `KMCTR`, `KMO`, `KMF`, `KMA`, `KDSA`, plus no-op treatment for `BPP`, `BPRP`, `NIAI`, and `PPA`.

The chunk closes by starting `s390_decode_2byte_and_irgen`, which decodes two-byte opcodes and dispatches to helpers defined across this and earlier chunks.

## Control Flow

Most helpers are straight-line lowering routines: read guest registers or memory, compute IR expressions, write guest state, and optionally update the s390 condition code.

Several instruction families emit explicit simulated loops:

- `CLC_EX`, `MVC_EX`, `MVCIN_EX`, `TR_EX`, `s390_irgen_xonc`, `MVCRL`, `CKSM`, and many string helpers use hidden counter guest state via `get_counter_*` and `put_counter_*`, then call `iterate_if` or `iterate`.
- `CLCL`, `CLCLE`, `MVCL`, `MVCLE`, `SRST`, `CLST`, `MVST`, Unicode conversion helpers, and translation helpers combine early exits with `next_insn_if` and loop continuation with `iterate`.
- Loops protect loads where architectural length can be zero by reading from `guest_IA_curr_instr` as a harmless dummy address before selecting pad bytes.

`EX`/`EXRL` are unusual. `s390_irgen_EX` reconstructs the target instruction bytes, uses `s390x_dirtyhelper_EX` to save/validate the target, restarts translation when the target or register-modified target changed, and special-cases common SS-format string instructions by calling `s390_irgen_EX_SS`. Otherwise it calls `s390_decode_and_irgen` recursively on `last_execute_target` bytes. `EXRL` can prefetch the target from a relative address and seed `last_execute_target`/`guest_IA_rel_base`.

Atomic compare-and-swap helpers emit `IRStmt_CAS` and use `yield_if` when the compare fails, matching architectural retry/yield behavior.

Many vector and facility helpers first check host facility globals. Missing support calls `emulation_failure(...)` and returns without emitting normal semantics. Supported but complex operations often emit an `IRDirty` call to `s390x_dirtyhelper_vec_op` or other helpers with explicit `fxState` read/write metadata.

Special pseudo-instructions stop the current block by setting `dis_res->whatNext` and `dis_res->jk_StopHere`; `inject_ir` also invalidates the current translation.

## State and Side Effects

Guest architectural state touched in this chunk includes:

- General-purpose registers through `get_gpr_*` and `put_gpr_*`, including byte/halfword/word/doubleword slices.
- Floating-point registers and FPC through `get_fpr_*`, `put_fpr_*`, `get_fpc_w0`, `put_fpc_w0`.
- Decimal floating-point register views through `get_dpr_*` and `put_dpr_*`.
- Vector registers through `get_vr_*`, `put_vr_*`, and guest vector offsets in dirty-helper `fxState`.
- Access registers through `get_ar_w0` and `put_ar_w0`.
- Condition code state through `s390_cc_set_val`, `s390_cc_set`, `s390_cc_thunk_put*`, `s390_cc_thunk_fill`, and `s390_call_calculate_cc/cond`.
- Hidden translator loop/execute state: `guest_IA_curr_instr`, `guest_IA_next_instr`, `guest_CMSTART`, `guest_CMLEN`, `last_execute_target`, `guest_IA_rel_base`, and the hidden counter register accessed by `get_counter_*`/`put_counter_*`.

Memory side effects occur through ordinary `load`/`store`, `IRStmt_CAS`, and dirty helpers with memory annotations (`mFx`, `mAddr`, `mSize`, `fxState`). Clock, crypto, compression, NNPA, Unicode conversion, vector Galois-field, min/max, byte permute, and other complex instructions are delegated to host C helpers or extension handlers.

## Dependencies

This chunk depends on shared translator infrastructure from earlier/later parts of the same source file and VEX:

- IR constructors and statement emission: `newTemp`, `assign`, `mkexpr`, `mktemp`, `mkU*`, `mkV128`, `mkite`, `load`, `store`, `stmt`, `unsafeIRDirty_*`, `mkIRExprCCall`, `mkIRCAS`.
- Guest-state accessors: `get_gpr_*`, `put_gpr_*`, `get_fpr_*`, `put_fpr_*`, `get_dpr_*`, `put_dpr_*`, `get_vr_*`, `put_vr_*`, `get_ar_w0`, `put_ar_w0`, `get_counter_*`, `put_counter_*`, `put_IA`, `mkaddr_expr`.
- Condition-code machinery and conversion helpers: `s390_cc_*`, `convert_vex_bfpcc_to_s390`, `convert_vex_dfpcc_to_s390`, `encode_bfp_rounding_mode`, `encode_dfp_rounding_mode`, `get_bfp_rounding_mode_from_fpc`, `is_valid_rounding_mode`.
- Vector helper expressions: `s390_V128_*`, `s390_vr_get_type`, `s390_vr_get_ftype`, `s390_vr_is_cs_set`, `s390_vr_is_zs_set`, `s390_vr_is_single_element_control_set`, `s390_vr_loadWithLength`, `s390_vr_storeWithLength`, `s390_getCountToBlockBoundary`, `s390_checksum_add`.
- Decoder macros and functions: format extractors such as `RR_r1`, `RR_r2`, `SSa_*`, `I_i`, `addr_rel_long`, `s390_decode_and_irgen`.
- Host facility flags: `s390_host_has_mi3`, `s390_host_has_vxd`, `s390_host_has_vxe`, `s390_host_has_vxe2`, `s390_host_has_vxe3`, `s390_host_has_nnpa`, `s390_host_has_msa5`, `s390_host_has_msa8`, `s390_host_has_msa9`, `s390_host_has_msa12`, `s390_host_has_dflt`.
- Dirty/helper functions: `s390x_dirtyhelper_EX`, `s390x_dirtyhelper_STCK`, `s390x_dirtyhelper_STCKF`, `s390x_dirtyhelper_STCKE`, `s390x_dirtyhelper_CUxy`, `s390x_dirtyhelper_vec_op`, `s390_do_cvb`, `s390_do_cvd`, `s390_do_cu*`, `s390_do_ecag`.
- Extension dispatch constants: `S390_EXT_*`, `S390_VEC_OP_*`, and emulation warning/failure enums.

## Risks and Edge Cases

- The execute-instruction path relies on global `last_execute_target` and `guest_IA_rel_base` state. Correctness depends on invalidating/restarting when target bytes or target address change. Special SS fast paths use cached decoded fields from `last_execute_target`.
- Multiple string helpers use VEX `mkite`, whose operands are both representable/evaluated in generated IR. The code contains explicit dummy-address workarounds for zero-length cases; similar changes elsewhere must preserve this pattern to avoid invalid guest loads.
- Many loops compare the pre-increment counter or length value after writing updated counter state. Off-by-one behavior is architectural and easy to disturb, especially because s390 SS lengths are commonly encoded as length-minus-one.
- CAS/CDS/CDSG correctness depends on big-endian `Iend_BE`, result ordering of high/low words, and yielding on failed compare.
- FPR pair and GPR pair validity is enforced with `s390_insn_assert`. Missing or misplaced assertions can translate architecturally invalid register pairs into silently wrong state.
- Rounding-mode validation is inconsistent by design across BFP and DFP conversions: some parameters are asserted, while some DFP m3 parameters are unused or handled through `encode_dfp_rounding_mode`.
- Several vector operations manually emulate 128-bit or lane behavior because VEX lacks a direct Iop. These are dense and sensitive to lane order, big-endian byte numbering, element-size `m` fields, and mask semantics.
- Dirty-helper calls must declare `mFx`/`mAddr`/`mSize` or `fxState` accurately for optimization, dependency tracking, and definedness checking. Several helper paths use a `cc` temp even when the helper does not visibly feed CC; future edits should verify whether the dirty helper actually returns meaningful CC.
- Host facility guards determine whether code emits semantics or an emulation failure. Decoder-level facility checks in other chunks must stay aligned with these helper-level checks.
- Some instructions are intentionally no-ops (`BPP`, `BPRP`, `NIAI`, `PPA`) or delegated to `extension(...)`; semantic coverage depends on extension implementations outside this chunk.
- `POPCNT` has a host-accelerated path for MI3 and a software path with different reduction widths depending on `m3`; condition-code and destination semantics must stay aligned between paths.
- `s390_irgen_VGM` computes `all_one` using shifts dependent on `max_idx`; the asserted `m4 <= 3` prevents undefined 64-bit shift cases.
- `s390_irgen_VDx` suppresses bad divisions when IDC is set by masking divisors and dividends; without IDC, division by zero/overflow behavior is delegated to VEX op behavior or extension semantics.
- `s390_irgen_CTZG` uses a CLZ-based expression for trailing zeros; zero input should be checked against expected s390 semantics in the merged report or tests.

## Unresolved Cross-Chunk References

- Decoder integration is incomplete in this chunk. `s390_decode_2byte_and_irgen` starts here but continues after line 18288, so the complete opcode-to-helper mapping is outside this chunk.
- Several helpers called here are defined outside the requested range, including core CC thunk implementations, register accessors, vector helper expression builders, `s390_irgen_PFPO`, `s390_irgen_BCTR`, `s390_irgen_BCR`, `s390_irgen_BASR`, `system_call`, `extension`, `restart_if`, `yield_if`, and `emulation_failure`.
- Dirty helper implementations and extension semantics are outside this chunk, especially `s390x_dirtyhelper_vec_op`, Unicode conversion helpers, clock helpers, crypto/compression/facility extension handlers, and NNPA operations.
- The exact layout of `s390x_vec_op_details_t` and the meaning of serialized fields are defined elsewhere; this chunk only populates the fields.
- Host facility detection and STFLE reporting consistency depend on code outside this range. The in-file comment before special instructions explicitly notes that new facility-dependent instructions may require `do_extension_STFLE` updates elsewhere.
- Earlier/later chunks likely contain the declarations of globals such as `last_execute_target`, `guest_IA_rel_base`, `guest_IA_curr_instr`, `guest_IA_next_instr`, `dis_res`, and `irsb`; this chunk relies on their shared translator lifetime.


### chunk_8ffc1c75441e_0003 lines 18289-20808

# Chunk Research: chunk_8ffc1c75441e_0003

Source: `sources/valgrind/VEX/priv/guest_s390_toIR.c`
Line range: 18289-20808

## Scope

This chunk covers the end of the S390 instruction decoder in VEX. It begins inside the tail of `s390_decode_2byte_and_irgen`, contains the full 4-byte and 6-byte opcode dispatchers, handles Valgrind "special" instruction preambles, and ends with the public `disInstr_S390` entry point that initializes per-instruction translation state before delegating to the worker decoder.

The code in this range is mostly dispatch glue: it recognizes instruction encodings, extracts fields with format macros, invokes `s390_irgen_*` or `s390_format_*` helpers, and translates decode status into `DisResult` behavior for the VEX dispatcher.

## APIs And Entry Points

- `s390_decode_4byte_and_irgen(const UChar *bytes)` decodes a 4-byte S390 instruction. It constructs a big-endian `UInt ovl`, then tries progressively broader switch keys:
  - `(ovl & 0xff0f0000) >> 16` for RI-format `0xa5xx` and `0xa7xx` immediates, tests, and relative branches.
  - `(ovl & 0xffff0000) >> 16` for many `0xb2xx`, `0xb3xx`, and `0xb9xx` register, control, floating-point, decimal floating-point, crypto, and miscellaneous instructions.
  - `(ovl & 0xff000000) >> 24` for classic 4-byte RX/RS/SI opcodes such as loads, stores, arithmetic, branches, shifts, compare-and-swap, and string/memory forms.
- `s390_decode_6byte_and_irgen(const UChar *bytes)` decodes a 6-byte instruction. It constructs a big-endian `ULong ovl` from the six source bytes shifted into the high 48 bits and dispatches with several masks:
  - `((ovl >> 16) & 0xff00000000ffULL)` for `e3`, `e6`, `e7`, `eb`, `ec`, and `ed` extended opcode families.
  - `(((ovl >> 16) & 0xff0f00000000ULL) >> 32)` for RIL-style `c0`, `c2`, `c4`, `c6`, `c8`, and `cc` families.
  - `(((ovl >> 16) & 0xff0000000000ULL) >> 40)` for SS/SMI/MII families including `MVC`, `NC`, `CLC`, `OC`, `XC`, `TR`, `MVCIN`, `BPRP`, and `BPP`.
  - `(((ovl >> 16) & 0xffff00000000ULL) >> 32)` for selected `e5xx` SSE/SIL/system instructions.
- `s390_decode_special_and_irgen(const UChar *bytes)` handles Valgrind's special instruction payload after the 8-byte preamble. It maps `lr r2,r2`, `lr r3,r3`, `lr r4,r4`, and `lr r5,r5` encodings to `s390_irgen_client_request`, `s390_irgen_guest_NRADDR`, `s390_irgen_call_noredir`, and `s390_irgen_inject_ir`.
- `s390_decode_and_irgen(const UChar *bytes, UInt insn_length, DisResult *dres)` is the central decode orchestrator. It installs the global `dis_res`, detects the special preamble, optionally traces disassembly, delegates to the 2-, 4-, or 6-byte decoder, applies the execute-instruction stop rule, converts specification exceptions to decode status, and emits diagnostic text for failed decodes.
- `disInstr_S390_WRK(const UChar *insn)` computes instruction length from the first byte, initializes a `DisResult`, calls `s390_decode_and_irgen`, and writes the guest instruction address for success or failure.
- `disInstr_S390(...)` is the externally visible S390-to-IR entry point in this chunk. It asserts `VexArchS390X`, initializes global translation context (`guest_IA_curr_instr`, `guest_IA_rel_base`, `irsb`, `sigill_diag`), and calls `disInstr_S390_WRK(guest_code + delta)`.

## Dispatch Coverage

The end of `s390_decode_2byte_and_irgen` visible here handles 2-byte RR opcodes from `0x0f` through `0x3f`. Implemented cases include integer register operations such as `CLCL`, `LPR`, `LNR`, `LTR`, `LCR`, `NR`, `CLR`, `OR`, `XR`, `LR`, `CR`, `AR`, `SR`, `MR`, `DR`, `ALR`, `SLR`, plus floating register loads `LDR` and `LER`; many older floating-point RR operations in this tail are explicitly marked unimplemented.

The 4-byte decoder has dense implemented support for:

- RI immediates: insert, logical immediate, test-under-mask, relative branches, load-halfword immediate, add/multiply/compare immediate.
- Control/system-ish `b2xx` operations where implemented: clock stores, program mask and floating-point-control operations, access-register operations, string search/translate helpers, UTF conversion helpers, `STFLE`, rounding-mode operations, and processor assist instructions.
- Binary and IEEE floating-point register operations in `b3xx`, including sign/load/test/comparison/arithmetic/square-root, fused multiply-add/subtract, conversion helpers, decimal floating-point arithmetic, and DFP support where implemented.
- 64-bit integer, crypto, rotate/bit, population-count, conditional-load/select, and two-/three-register arithmetic/logical operations in `b9xx`.
- Classic RX/RS/SI opcodes for memory/register arithmetic, loads/stores, branch on count/condition, shifts, immediate byte operations, load/store multiple, access-register multiple, compare-and-swap, and character mask operations.

The 6-byte decoder has broad coverage for:

- `e3` RXY memory/register and long-displacement forms, including 64-bit loads/stores/arithmetic, byte/halfword/word variants, logical operations, reverse-load/store, prefetch, high-word access, load-and-trap variants, and atomic load-and-* memory operations.
- `e6` and `e7` vector facilities: vector load/store, element access, shifts/rotates, insert/replicate/generate masks, string/vector compare/search, permute/select/blend, integer arithmetic, Galois-field operations, and vector floating-point operations.
- `eb` RSY/SIY long-displacement forms: load/store multiple, shifts, compare logical under mask, compare-and-swap, branch-on-index, extended compare-and-trap/load-on-condition/store-on-condition, and load-and-* atomics.
- `ec` RIE/RRS/RIS forms: branch relative on index, load-on-condition immediate, rotate/insert selected bits, compare-and-branch/jump/trap immediate, add-immediate-and-keep, and branch/trap formats.
- `ed` RXE/RXF floating-point and decimal floating-point memory forms: load/convert/test/floating arithmetic, shift decimal floating, test data class, and long-displacement float load/store variants.
- `c*`, `d*`, and `e5*` families: RIL relative/load-immediate/load-relative operations, SS string/memory operations, `XC` same-location optimization, branch prediction preloads, and selected SIL/SSE immediate-to-storage operations.

Unsupported architected instructions are represented by `goto unimplemented`, which returns `S390_DECODE_UNIMPLEMENTED_INSN`; unmapped opcode keys fall through to `S390_DECODE_UNKNOWN_INSN`.

## Control Flow

Each decoder follows the same local pattern: build an overlay word, try one or more switch tables, call the appropriate IR generator or format adapter for recognized instructions, and jump to `ok`. Cases marked unimplemented jump to `unimplemented`. If all switch tables miss, the decoder returns `S390_DECODE_UNKNOWN_INSN`.

`s390_decode_and_irgen` first checks for the 8-byte special preamble sequence `18ff 1811 1822 1833`. If present, it forces `insn_length` to `S390_SPECIAL_OP_PREAMBLE_SIZE + S390_SPECIAL_OP_SIZE`, updates `guest_IA_next_instr`, and decodes the following special payload. Otherwise it optionally prints a disassembly when `VEX_TRACE_FE` is enabled, then dispatches by the precomputed instruction length: 2, 4, or 6 bytes. Any other length is a decode error.

After normal decode, `s390_decode_and_irgen` checks the next instruction bytes. If the current `DisResult` still says `Dis_Continue` and the following instruction is an execute form (`0x44` or `0xc6` with low nibble zero in the next byte), it emits the next IA, changes `whatNext` to `Dis_StopHere`, and sets `jk_StopHere = Ijk_Boring`. This intentionally stops a block before an execute instruction that will depend on the current program state.

On successful decode, `s390_decode_and_irgen` calls `is_specification_exception()`. A pending specification exception changes status to `S390_DECODE_SPECIFICATION_EXCEPTION`; otherwise the function returns the decoded instruction length. Failed statuses optionally produce `sigill_diag` output with raw instruction bytes and, for unimplemented/specification-exception cases, a disassembly string.

`disInstr_S390_WRK` computes the S390 instruction length from the two high bits of the first byte: `00` maps to 2 bytes, `01` and `10` to 4 bytes, and `11` to 6 bytes. It initializes `dres` for continuation, calls the central decoder, and then either:

- on failure, writes the current IA back to guest state, sets `dres.len = 0`, `whatNext = Dis_StopHere`, and `jk_StopHere = Ijk_NoDecode`; or
- on success, writes `guest_IA_next_instr` for ordinary `Dis_Continue`, and also for `Dis_StopHere` only when the stop kind is `Ijk_EmWarn` or `Ijk_EmFail`.

## State Mutations

State changed directly in this chunk includes:

- `dis_res`, a global pointer set to the active `DisResult` before any instruction generator runs.
- `guest_IA_next_instr`, normally set from `guest_IA_curr_instr + insn_length`, and reset for special instruction preambles whose logical size is larger than the first decoded instruction length.
- Guest IA in the IR stream via `put_IA(mkaddr_expr(...))` on ordinary success, execute-stop success, emulation warning/failure stops, and decode failures.
- `DisResult` fields: `len`, `whatNext`, `jk_StopHere`, and `hint`.
- `guest_IA_curr_instr`, `guest_IA_rel_base`, `irsb`, and `sigill_diag` in `disInstr_S390`.
- IR side effects produced by the called `s390_irgen_*` helpers and `s390_format_*` wrappers. The specific register/memory/condition-code mutations live outside this chunk.

The dispatchers themselves mostly avoid local persistent state. Their main state is the decoded overlay value (`ovl`) and the extracted operands passed into IR generation.

## Dependencies

This chunk depends heavily on definitions from earlier in `guest_s390_toIR.c` and VEX headers:

- Types and enums: `UChar`, `UInt`, `ULong`, `Addr`, `Long`, `Bool`, `IRSB`, `DisResult`, `VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `s390_decode_t`, `S390_DECODE_*`, `Dis_Continue`, `Dis_StopHere`, and `Ijk_*`.
- Operand extractors for instruction formats: `RR_*`, `RI_*`, `RRE_*`, `RRF*_*`, `RRD_*`, `RX*`, `RS*`, `S*`, `RXY*`, `V*`, `RIL_*`, `MII_*`, `SMI_*`, `SSa_*`, `SSE_*`, `SIL_*`, `RIE*_*`, `RRS/RIS` helpers, and related macros.
- Format adapters such as `s390_format_RX`, `s390_format_RS`, `s390_format_RXY`, `s390_format_RSY`, `s390_format_VRX`, `s390_format_VRR*`, `s390_format_VRI*`, `s390_format_RXE0`, `s390_format_RXF`, `s390_format_SSa`, `s390_format_SIL`, and others.
- Hundreds of `s390_irgen_*` instruction generators that produce the actual VEX IR and update condition-code or special state semantics.
- Global translation state and helpers: `guest_IA_curr_instr`, `guest_IA_next_instr`, `guest_IA_rel_base`, `last_execute_target`, `Invalid_execute_target`, `irsb`, `sigill_diag`, `put_IA`, `mkaddr_expr`, `is_specification_exception`, `s390_disasm`, `vex_traceflags`, `VEX_TRACE_FE`, `vex_printf`, `vpanic`, `vassert`, and `UNLIKELY`.
- Special-instruction constants `S390_SPECIAL_OP_PREAMBLE_SIZE` and `S390_SPECIAL_OP_SIZE`.

## Risks And Edge Cases

- The chunk starts in the middle of `s390_decode_2byte_and_irgen`, so the first opcode families and the overlay construction for 2-byte instructions are outside this range.
- The 4-byte and 6-byte switch tables rely on precise masks. A wrong mask or shifted overlay value would silently route opcodes to unknown/unimplemented status or to the wrong format extractor.
- The 6-byte overlay stores the six instruction bytes in the high 48 bits of a `ULong`; all later mask constants and extractors depend on that convention.
- The special preamble path assumes the caller can safely read the full preamble and payload bytes. `disInstr_S390_WRK` initially computes length from only `insn[0]`, then the central decoder overrides `insn_length` after matching the full 8-byte preamble.
- The execute-stop lookahead reads `bytes[insn_length]` and possibly `bytes[insn_length + 1]`. Correctness depends on the dispatcher supplying enough readable bytes beyond the current instruction.
- Many architected operations are intentionally unimplemented. This is different from unknown opcodes: diagnostic behavior can include disassembly for unimplemented instructions, and callers may treat unsupported-but-known instructions differently from invalid encodings.
- The `XC` SS case has a same-location fast path when both storage operands match exactly. That optimization depends on `SSa_b*` and `SSa_d*` extraction correctly identifying aliasing.
- `sigill_diag` failure printing iterates by two-byte units. This matches S390 instruction alignment and lengths, but malformed non-2/4/6 lengths would be risky; the normal length computation prevents that before diagnostics.
- `disInstr_S390_WRK` only advances IA automatically for `Dis_Continue` and for emulation warning/failure stops. Other stop kinds must have been fully prepared by the specific IR generator.
- `guest_IA_rel_base` is updated only when `last_execute_target == Invalid_execute_target`. Cross-chunk execute-instruction handling determines when this base remains pinned across translations.

## Unresolved Cross-Chunk References

- The body and beginning of `s390_decode_2byte_and_irgen` precede this chunk, including earlier RR opcode cases and local overlay setup.
- All instruction semantics live in earlier `s390_irgen_*` and `s390_format_*` helpers. This chunk shows which helper is selected, not the generated IR for each instruction.
- Operand extractor macros and instruction-format definitions are outside this range; the report infers operand roles from macro names visible at call sites.
- The global declarations for `dis_res`, `guest_IA_curr_instr`, `guest_IA_next_instr`, `guest_IA_rel_base`, `irsb`, `sigill_diag`, `last_execute_target`, and special preamble constants are outside this range.
- The higher-level VEX dispatcher that calls `disInstr_S390`, supplies `guest_code`, and guarantees readable bytes for lookahead is outside this chunk.
- The precise lifecycle of `last_execute_target` and execute-relative address handling is only visible through references here; the mutation and reset logic must be read in earlier chunks.


# Research: sources/valgrind/VEX/priv/guest_x86_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4f91a3cee0b7_0001: lines 1-7878
- chunk_e2f98c08da91_0002: lines 7879-15270
- chunk_4effba251f6c_0003: lines 15271-16093

## Synthesized Findings

### chunk_4f91a3cee0b7_0001 lines 1-7878

# Chunk Research: chunk_4f91a3cee0b7_0001

Source path: `sources/valgrind/VEX/priv/guest_x86_toIR.c`
Line range: 1-7878

## Scope

This chunk is the opening half of VEX's x86-to-IR translator. It includes the file-level limitations/TODOs, global translator state, guest-state offset macros, instruction-stream decoding helpers, generic IR construction helpers, lazy x86 EFLAGS machinery, ModRM/SIB addressing-mode decoding, many common integer instruction decoders, string/REP handling, x87 floating-point decoding, MMX decoding, miscellaneous bit and control-transfer helpers, segment-register moves, return handling, and the first SSE/SSE2/SSE3 helper layer. The chunk ends inside `dis_PSIGN_helper`, so SSSE3 helper coverage is incomplete.

The code in this range is not a standalone translator entry point. It defines support routines and many instruction-family decoders used by the later top-level `disInstr_X86_WRK`/`disInstr_X86` logic outside this chunk.

## APIs And Helpers Defined

- Global translation context: `host_endness`, `guest_code`, `guest_EIP_bbstart`, `guest_EIP_curr_instr`, and `irsb` are file-static globals set by the top-level decoder outside this range and read by almost every helper.
- Debug formatting macros: `DIP` emits frontend trace output through `vex_printf`; `DIS` formats disassembly fragments into caller buffers.
- Guest-state offset macros: `OFFB_*` names map `VexGuestX86State` fields for integer registers, EIP, lazy condition-code fields, x87 stack state, segment registers, descriptor tables, SSE rounding/XMM registers, emulation notes, client-request metadata, and no-redirection addresses.
- Instruction-stream helpers: `getIByte`, `getUChar`, `getUDisp16`, `getUDisp32`, `getUDisp`, `getSDisp8`, `getSDisp16`, `getSDisp`, `gregOfRM`, `eregOfRM`, and `epartIsReg` decode bytes, immediates, displacements, and ModRM fields from `guest_code`.
- IR construction wrappers: `stmt`, `newTemp`, `assign`, `storeLE`, `loadLE`, `unop`, `binop`, `triop`, `mkexpr`, `mkU8`, `mkU16`, `mkU32`, `mkU64`, `mkU`, `mkV128`, `mkSizedOp`, `mkWidenOp`, `widenUto32`, `widenSto32`, `narrowTo`, and `mkAnd1` centralize VEX IR emission and type-sensitive conversions.
- Register accessors: `getIReg`/`putIReg`, `getSReg`/`putSReg`, XMM whole-register and lane accessors, and MMX accessors map architectural operands to `IRExpr_Get`, `IRStmt_Put`, and x87/MMX register-array locations.
- Atomic memory helper: `casLE` emits an `IRStmt_CAS` and a restart side exit to `guest_EIP_curr_instr` when compare-and-swap fails. It supports 8/16/32-bit little-endian operations.
- EFLAGS helpers: `mk_x86g_calculate_eflags_all`, `mk_x86g_calculate_condition`, `mk_x86g_calculate_eflags_c`, `setFlags_DEP1_DEP2`, `setFlags_DEP1`, `setFlags_DEP1_DEP2_shift`, `setFlags_INC_DEC`, `setFlags_MUL`, `set_EFLAGS_from_value`, `codegen_SAHF`, and `codegen_LAHF` build or consume the lazy condition-code thunk.
- Addressing helpers: `sorbTxt`, `handleSegOverride`, `disAMode`, and `lengthAMode` decode IA-32 addressing forms, including SIB addressing and segment overrides.
- Integer decoder families: `dis_op2_E_G`, `dis_op2_G_E`, `dis_mov_E_G`, `dis_mov_G_E`, `dis_op_imm_A`, `dis_movx_E_G`, `codegen_div`, `dis_Grp1`, `dis_Grp2`, `dis_Grp3`, `dis_Grp4`, `dis_Grp5`, `dis_Grp8_Imm`, `dis_mul_E_G`, `dis_imul_I_E_G`, `gen_POPCOUNT`, and `gen_LZCNT`.
- Control-flow helpers: `jmp_lit`, `jmp_treg`, `jcc_01`, and `dis_ret` modify `DisResult`, write `guest_EIP`, and choose the appropriate `IRJumpKind`.
- String/REP helpers: `dis_string_op_increment`, `dis_string_op`, `dis_MOVS`, `dis_LODS`, `dis_STOS`, `dis_CMPS`, `dis_SCAS`, and `dis_REP_op`.
- x87 helpers and decoder: stack/tag accessors, `put_emwarn`, `get_FPU_sw`, arithmetic/comparison helper routines, and `dis_FPU` decode the `0xD8`-`0xDF` x87 opcode space visible in this range.
- MMX helpers and decoder: `do_MMX_preamble`, `do_EMMS_preamble`, `getMMXReg`, `putMMXReg`, `dis_MMXop_regmem_to_reg`, MMX shift helpers, and `dis_MMX`.
- Miscellaneous arithmetic/control helpers: `dis_SHLRD_Gv_Ev`, `dis_bt_G_E`, `dis_bs_E_G`, `codegen_xchg_eAX_Reg`, `dis_cmpxchg_G_E`, `dis_cmov_E_G`, `dis_xadd_G_E`, segment-register move/push/pop helpers, and `dis_ret`.
- SSE helper layer: `requiresRMode`, full/low-lane SSE floating-point helpers, integer vector helpers, comparison selector/decoder helpers, shift helpers, SSE rounding-mode accessors, vector breakup/assembly helpers, and SSSE3 helpers beginning with `dis_PMULHRSW_helper` and the first half of `dis_PSIGN_helper`.

## Control Flow

Most functions in this chunk follow a decoder-helper pattern: read bytes from `guest_code` at `delta`, decode ModRM/SIB/immediate operands, emit IR statements into global `irsb`, optionally update `DisResult`, print a disassembly trace through `DIP`, and return the advanced `delta`.

For register-vs-memory operands, helpers branch on `epartIsReg(modrm)`. Register cases use `getIReg`/`putIReg` or vector/MMX equivalents directly. Memory cases call `disAMode`, use `loadLE`/`storeLE`, and add the addressing-mode length to the returned delta. Locked memory read-modify-write instructions use `casLE` or direct `IRStmt_CAS`.

Control-transfer helpers do not return through normal fallthrough semantics. `jmp_lit`, `jmp_treg`, `jcc_01`, `dis_Grp5` call/jmp cases, `dis_REP_op`, and `dis_ret` set `dres->whatNext = Dis_StopHere`, set `dres->jk_StopHere`, and write `guest_EIP` or emit guarded exits.

Lazy EFLAGS are central to integer control flow. Arithmetic helpers usually write `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP` rather than materializing all flags. Consumers such as conditional jumps, conditional moves, `SAHF`/`LAHF`, rotate-through-carry, and `setFlags_INC_DEC` call helper C functions like `x86g_calculate_condition` or `x86g_calculate_eflags_c` to force just the required flag state.

REP string operations are modelled as bounded one-iteration loops. `dis_REP_op` exits to the next instruction when `ECX == 0`, decrements `ECX`, emits one string operation, then either jumps back to the same guest EIP or exits/falls to the next instruction based on a condition such as Z/NZ.

x87 decoding is a large nested switch over the primary `0xD8`-`0xDF` opcode and ModRM byte. Memory forms use `disAMode`; register forms use ModRM ranges. Many complex environment or 80-bit operations are delegated to dirty helpers that declare memory and guest-state effects explicitly.

MMX and SSE helpers are mostly table-driven by opcode-to-`IROp` switches. MMX operations first call `do_MMX_preamble` to model x87/MMX aliasing effects, except `EMMS` is handled separately by `do_EMMS_preamble`. SSE helpers in this chunk only build shared operation patterns; the opcode dispatch that calls many of them continues after the chunk.

## State And Data Effects

- IR emission state is held in global `irsb`; all `stmt` and `newTemp` calls mutate the current IRSB or its type environment.
- Guest integer and segment state is read/written via `VexGuestX86State` offsets. Sub-register writes depend on little-endian host layout.
- `guest_EIP` is updated for taken control transfers, synthetic exits, restart paths, and warning exits. Some normal decoder helpers only return length and leave final EIP advancement to top-level code outside this chunk.
- Lazy condition-code state uses `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`. Integer arithmetic, comparisons, tests, shifts, rotates, bit tests, `BSF`/`BSR`, x87 `UCOMI`, `SAHF`, and `set_EFLAGS_from_value` all write this state.
- Direction, ID, and alignment-check flags are separate pseudo-registers: `DFLAG`, `IDFLAG`, and `ACFLAG`. `set_EFLAGS_from_value` updates them and can emit an AC emulation warning.
- Segment overrides call `x86g_use_seg_selector` with LDT/GDT pointers and can side-exit with `Ijk_MapFail` if translation fails.
- Memory side effects include normal little-endian loads/stores, compare-and-swap for locked operations, string memory operations, stack pushes/pops/calls/returns, MMX/SSE memory operands, x87 state save/restore, and dirty helper memory reads/writes.
- x87 state uses `FTOP`, `FPTAG[]`, `FPREG[]`, `FC3210`, and `FPROUND`. Stack underflow/overflow is approximated through tag checks that yield QNaN or mark tags rather than raising real FP exceptions.
- MMX aliases `FPREG[]` as 64-bit MMX registers and changes x87 tags/FTOP according to IA-32 MMX rules.
- SSE state uses XMM registers and `SSEROUND`; this chunk provides lane-level access and helpers for full-register, low-scalar, integer-vector, comparison, and shift transformations.
- Emulation-warning state is written through `guest_EMNOTE`, with exits of kind `Ijk_EmWarn` for unsupported/approximated behavior such as some FPU control-word and AC-flag cases.

## Dependencies

- VEX core IR APIs and types from `libvex_basictypes.h`, `libvex_ir.h`, `libvex.h`, `main_util.h`, `main_globals.h`, and `guest_generic_bb_to_IR.h`.
- x86 guest-state layout and helper declarations from `libvex_guest_x86.h` and `guest_x86_defs.h`.
- Generic x87/SSE helpers from `guest_generic_x87.h` and the included `guest_generic_sse.h`.
- External clean/dirty helpers referenced by generated IR include `x86g_calculate_eflags_all`, `x86g_calculate_condition`, `x86g_calculate_eflags_c`, `x86g_use_seg_selector`, `x86g_calculate_RCL`, `x86g_calculate_RCR`, x87 environment/save/restore helpers, F80 load/store helpers, FPU control-word helpers, `x86g_calculate_FXAM`, `x86amd64g_calculate_FXTRACT`, MMX helper functions such as `x86g_calculate_mmx_pmaddwd` and `x86g_calculate_mmx_psadbw`, and numerous IR primitive operations.
- `DisResult`, `IRJumpKind`, `VexAbiInfo`, `VexGuestX86State`, `X86Condcode`, `X86G_CC_*`, `X86G_FC_*`, and `EmWarn_*` definitions are outside this chunk.
- The top-level decoder outside this range is responsible for initializing the globals, parsing prefixes, selecting these helpers, validating lock-prefix legality for many opcodes, setting final instruction lengths, and exposing the public translator entry point.

## Risks And Invariants

- This module is intentionally global-state driven and the file comment says it is not thread-safe. Any concurrent translation using the same process-global variables would corrupt decode state.
- Host endianness is asserted to be little-endian for sub-register and XMM lane offsets. Porting this translator to a big-endian host requires more than mechanical changes.
- `casLE` restarts failed locked operations with `Ijk_Boring`; the file-level comment says this should ideally be `Ijk_NoRedir`, so redirection during retry is a known semantic risk.
- Lazy flags are type-sensitive and order-sensitive. Helpers such as `setFlags_INC_DEC`, `helper_ADC`, and `helper_SBB` must compute old carry before overwriting the thunk fields.
- Many undefined or partially defined x86 flag results are forced to zero. This is a deliberate simplification but can differ from hardware for programs that observe undefined flags.
- x87 behavior is approximate by design: all arithmetic is represented as 64-bit, many operations use fake round-to-nearest rounding, FP exceptions are mostly omitted, C1/A/S flag details are often forced or ignored, and stack errors become QNaNs/tag changes rather than precise exceptions.
- Dirty helpers must accurately declare memory and guest-state effects. Wrong `mFx`, `mSize`, or `fxState` metadata can break optimization, instrumentation, or definedness tracking.
- Segment override translation can side-exit on map failure; callers must pass the correct `guest_EIP_curr_instr` and preserve the virtual-address expression's type.
- `dis_bt_G_E` uses the guest stack as a temporary for register destinations and assumes `vbi->guest_stack_redzone_size == 0`; using this path under a nonzero red zone would violate its assertion.
- Instruction length accounting is split across helper return values and caller knowledge. Any mismatch between `disAMode`/`lengthAMode`, immediate sizes, and top-level prefix handling can desynchronize decoding.
- The chunk contains many duplicated-looking opcode cases and comments documenting uncertainty. Changes should be validated with targeted instruction tests, especially locked RMW, REP, x87 comparisons/control words, MMX/x87 aliasing, and low-lane SSE operations.
- The requested line range cuts `dis_PSIGN_helper` after its initial assignments, so any report on SSSE3 helper correctness from this chunk alone is necessarily incomplete.

## Unresolved Cross-Chunk References

- `disInstr_X86_WRK` and public `disInstr_X86` are outside this chunk; they connect prefix decoding, opcode dispatch, these helper functions, final EIP advancement, decode failure handling, and exported translator behavior.
- The second half of `guest_x86_toIR.c` contains the remainder of `dis_PSIGN_helper`, later SSSE3/SSE4 helpers, alignment checks, lock-prefix validation, BSWAP, blend/PTEST helpers, and the large single-instruction dispatch switch.
- Exact semantics of helper C calls such as `x86g_use_seg_selector`, x87 environment helpers, F80 conversion helpers, and MMX helper routines require definitions in other VEX source files.
- `guest_generic_sse.h` is included in this chunk but not expanded here; helper macros or inline routines from that header affect SSE decoding behavior.
- Public type and constant definitions for condition codes, guest state layout, dirty-call metadata, and VEX IR operations are in headers and source files outside this chunk.
- Final validation of opcode coverage and prefix legality depends on the later dispatcher, so this chunk alone cannot prove which helper paths are reachable for each byte sequence.


### chunk_e2f98c08da91_0002 lines 7879-15270

# Chunk Research: chunk_e2f98c08da91_0002

Source path: `sources/valgrind/VEX/priv/guest_x86_toIR.c`  
Line range: 7879-15270

## Scope

This chunk covers a large middle slice of the 32-bit x86-to-VEX IR decoder. It begins inside the tail of `dis_PSIGN_helper`, includes helper functions for SSSE3/SSE4 and LOCK-prefix validation, then enters `disInstr_X86_WRK`, the main single-instruction decoder. The range runs through special Valgrind pseudo-instructions, prefix parsing, SSE/MMXEXT/SSE2/SSE3/SSSE3/SSE4 opcode handling, and the first large part of the baseline one-byte opcode switch. It ends inside `case 0xF7` for Grp3 `Ev`.

The chunk is executable translator code, not generated data. Its primary output is IR appended to the global `irsb`, plus an updated `DisResult` describing whether decoding continues or stops at a control-flow boundary.

## APIs And Entry Points

- `dis_PABS_helper(IRExpr* aax, Int laneszB)`: builds 64-bit lane-wise absolute value IR for SSSE3 `PABS{B,W,D}` using lane sizes 1, 2, or 4 bytes.
- `dis_PALIGNR_XMM_helper(IRTemp hi64, IRTemp lo64, Int byteShift)`: combines two 64-bit halves for XMM `PALIGNR` sub-byte ranges.
- `gen_SEGV_if_not_16_aligned(IRTemp effective_addr)`: emits an `IRStmt_Exit` to `Ijk_SigSEGV` and restarts the current instruction if an effective address is not 16-byte aligned.
- `can_be_used_with_LOCK_prefix(const UChar* opc)`: validates whether the current opcode and ModRM form may legally use `LOCK` when the destination is memory.
- `math_BSWAP(IRTemp t1, IRType ty)`: emits byte-swap IR for 16-bit and 32-bit values, used by `MOVBE` in this chunk and by later baseline `BSWAP`.
- `decode_sse4_blend_imm(...)` and `decode_sse4_blend(...)`: shared decoders for SSE4 immediate and XMM0-controlled blend instructions.
- `finish_xTESTy(IRTemp andV, IRTemp andnV)` and `dis_xTESTy_128(...)`: implement SSE4 `PTEST` flag updates.
- `disInstr_X86_WRK(Bool* expect_CAS, Long delta64, const VexArchInfo* archinfo, const VexAbiInfo* vbi, Bool sigill_diag)`: main decoder body for one instruction. This chunk contains its prologue and most of its SSE and baseline dispatch, but not the function end.

These functions rely on file-local IR construction APIs defined before this chunk: `newTemp`, `assign`, `stmt`, `loadLE`, `storeLE`, `putIReg`, `getIReg`, `putXMMReg`, `getXMMReg`, `disAMode`, `jmp_lit`, `jmp_treg`, and flag helpers.

## Control Flow

`disInstr_X86_WRK` initializes local decode state, validates that `guest_EIP_bbstart + delta` matches `guest_EIP_curr_instr`, and then follows a layered decode pipeline:

1. Detects Valgrind "Special" 14-byte instruction sequences after a 12-byte `roll %edi` preamble. Recognized forms implement client requests, `guest_NRADDR` reads, no-redirection calls, and IR injection.
2. Recognizes special NOP forms before normal prefix handling, including JVM multi-segment `nop`, binutils padded `nopw`, CS-prefixed `leal %esi,%esi` NOP variants, and CET-compatible `0F 19/1C/1D/1E/1F` NOP forms with arbitrary prefix/address forms.
3. Parses a bounded set of prefixes: operand-size override `0x66`, LOCK `0xF0`, and segment overrides except CS, which is only accepted for branch hints. `F2` and `F3` are intentionally left for instruction-specific decoders.
4. If `LOCK` was seen, calls `can_be_used_with_LOCK_prefix`; invalid LOCK usage forces decode failure and clears `expect_CAS`.
5. Runs hardware-capability-gated SSE-family decoders. Baseline no-SSE CPUs skip to `after_sse_decoders`; MMXEXT-only CPUs decode a smaller integer SSE1 subset and then skip; SSE2 and SSE3 sections are gated by `archinfo->hwcaps`.
6. Uses ordered `if` cascades for SSE, SSE2, SSE3, SSSE3, and SSE4. Successful matches emit IR and jump to `decode_success`; unsupported operand forms fall through toward later sections or failure.
7. At `after_sse_decoders`, handles address-size override oddities, then decodes one-byte baseline opcodes in a large `switch`.

Within the baseline switch in this slice, control-flow instructions can end the block by setting `dres.whatNext = Dis_StopHere` through `jmp_lit`, `jmp_treg`, or `jcc_01`. Examples include `RET`, `IRET`, `CALL`, short/near jumps, conditional jumps, `INT`, system-call interrupts, `REP NOP`/`PAUSE`, and memory `XCHG` using CAS. Other instructions emit state changes and break back to the common decode-success tail outside this chunk.

## State

This chunk reads and writes guest state via VEX guest offsets and helper accessors:

- Integer registers, segment registers, XMM registers, MMX registers, EIP, ESP/stack memory, and EFLAGS-derived state (`OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, `OFFB_CC_NDEP`, `OFFB_DFLAG`, `OFFB_IDFLAG`, `OFFB_ACFLAG`).
- SSE state through XMM lanes and `OFFB_SSEROUND`; `LDMXCSR` and `STMXCSR` translate between native MXCSR and the internal rounding-mode field via helpers.
- x87/MMX/SSE aggregate state for `FXSAVE`/`FXRSTOR` through dirty helpers with explicit memory effects and `fxState` read/write descriptors.
- Translation cache invalidation state through `OFFB_CMSTART` and `OFFB_CMLEN` for IR injection and `CLFLUSH`.
- Decoder-local state: `delta`, `delta_start`, `sz`, `sorb`, `pfx_lock`, `n_prefixes`, `insn`, temporary IR temps, and `expect_CAS`.

Memory effects include normal guest loads/stores, stack pushes/pops, string operations delegated to helpers, non-temporal moves treated as ordinary stores/loads, masked stores (`MASKMOVQ`, `MASKMOVDQU`), and dirty I/O port helpers for `IN`/`OUT`.

## Dependencies

The chunk depends heavily on earlier helper definitions in this file:

- ModRM/addressing utilities: `gregOfRM`, `eregOfRM`, `epartIsReg`, `lengthAMode`, `disAMode`, `handleSegOverride`.
- Register and lane accessors for integer, segment, MMX, and XMM state.
- Flag calculation and update helpers: `mk_x86g_calculate_eflags_all`, `mk_x86g_calculate_condition`, `setFlags_INC_DEC`, `set_EFLAGS_from_value`, and many arithmetic group decoders.
- SIMD helpers and math builders such as `dis_SSE_E_to_G_all`, `dis_SSEint_E_to_G`, `dis_MMXop_regmem_to_reg`, `dis_SSE_shiftE_imm`, `dis_SSE_shiftG_byE`, `dis_PMULHRSW_helper`, `dis_PSIGN_helper`, `math_MPSADBW_128`, `math_BLEND*`, `math_PBLEND*`, `gen_POPCOUNT`, and `gen_LZCNT`.
- Dirty and clean helper C functions from the x86 guest helper layer, including `x86g_dirtyhelper_FXSAVE`, `x86g_dirtyhelper_FXRSTOR`, `x86g_check_ldmxcsr`, `x86g_create_mxcsr`, arithmetic decimal helpers, I/O helpers, `x86g_calculate_mmx_pmaddwd`, and `x86g_calculate_mmx_psadbw`.
- Architecture capability flags from `VexArchInfo`: `VEX_HWCAPS_X86_MMXEXT`, `VEX_HWCAPS_X86_SSE2`, `VEX_HWCAPS_X86_SSE3`, and `VEX_HWCAPS_X86_LZCNT`.

The surrounding function epilogue, `decode_success`/`decode_failure` labels, final EIP update, and outer retry logic for LOCK-prefixed instructions are outside this chunk.

## Instruction Coverage

The SIMD decoder in this range covers:

- SSE1 scalar and packed single-precision arithmetic, compares, conversions, moves, shuffles, mask extraction, reciprocal/sqrt estimates, MXCSR load/store, prefetches, fences, and MMXEXT packed integer operations.
- SSE2 packed/scalar double arithmetic, conversions among integer/single/double/MMX/XMM forms, aligned/unaligned moves, `MOVD/MOVQ`, non-temporal stores, `MASKMOVDQU`, integer packed arithmetic/comparisons/unpacks/shifts, `CLFLUSH`, and MMX-class `PADDQ/PSUBQ/PMULUDQ`.
- SSE3 duplicate, horizontal add/sub, add-sub, and `LDDQU` instructions.
- SSSE3 `PMADDUBSW`, horizontal packed add/sub, `PMULHRSW`, `PSIGN*`, `PABS*`, `PALIGNR`, `PSHUFB`, and `MOVBE`.
- SSE4 `PTEST`, `MOVNTDQA`, `PEXTRD`, `PINSRD`, `MPSADBW`, blend variants, `PCMPEQQ`, `PACKUSDW`, signed/unsigned min/max, `PMULLD`, `ROUNDSS/ROUNDSD`, `POPCNT`, and capability-gated `LZCNT`.

The baseline switch portion in this range covers control flow, decimal adjust instructions, sign/width conversion, FPU dispatch, INC/DEC, interrupts/syscalls, jumps/loops, `IMUL`, many `MOV` forms, immediate and register/memory arithmetic/logical operations, stack operations, string ops with and without REP/REPE/REPNE, direction/carry flag manipulation, `SALC`, `XCHG`, `XLAT`, `IN`/`OUT`, Grp1, Grp2, and the start of Grp3.

## Risks

- The chunk starts and ends mid-function. Reading it alone hides the start of `dis_PSIGN_helper`, the end of `case 0xF7`, and the common success/failure cleanup in `disInstr_X86_WRK`.
- Prefix handling is order-sensitive. `0x66` changes `sz`, while `F2/F3` remain in `insn[]` for SSE/scalar and REP handling; moving cases can change decode precedence.
- `LOCK` handling depends on `expect_CAS` matching actual generated IRCAS statements. Memory `XCHG` sets `expect_CAS` even without an explicit LOCK prefix.
- Alignment behavior is instruction-specific. Several 128-bit memory forms call `gen_SEGV_if_not_16_aligned`, while unaligned forms intentionally do not. Some SSE4 min/max comments explicitly note missing alignment checks.
- Some reg-reg forms deliberately fall through because no test case or no valid encoding is expected. Treating every fallthrough as accidental would be risky.
- Many floating operations use `get_FAKE_roundingmode()` with `XXXROUNDINGFIXME` comments, so exact rounding-mode fidelity is known to be imperfect in those paths.
- `FXSAVE`/`FXRSTOR`, I/O port instructions, MXCSR conversion, decimal adjust, and some SIMD reductions depend on C helpers. Incorrect effect descriptors can break instrumentation or definedness tracking.
- Several translations are intentionally "poor" or "less than ideal" for performance but semantically acceptable; optimizing them requires backend IR-op availability awareness.
- Segment override support is partial. CS is accepted only as branch hint in prefix parsing, and string ops reject segment overrides in some paths to avoid helper assertions.

## Unresolved Cross-Chunk References

- Lines before 7879 contain the start of `dis_PSIGN_helper`, including local declarations and the `laneszB` switch used by the first visible statements.
- Earlier chunks define most helper APIs used here, including address decoding, flag helpers, group decoders, MMX/SSE shared decoders, string-operation helpers, and the `decode_success`/`decode_failure` labels targeted by this slice.
- Lines after 15270 contain the remainder of Grp3 `Ev`, subsequent baseline opcode cases, and the final return behavior of `disInstr_X86_WRK`.
- The outer public decoder that calls `disInstr_X86_WRK` and checks `expect_CAS` is outside this range.
- SSE4 helper math functions passed into the blend and MPSADBW paths are referenced here but implemented outside this chunk.


### chunk_4effba251f6c_0003 lines 15271-16093

# Chunk Research: chunk_4effba251f6c_0003

Source path: `sources/valgrind/VEX/priv/guest_x86_toIR.c`
Line range: 15271-16093

## Scope

This chunk is the final slice of the x86 instruction decoder implementation in `guest_x86_toIR.c`. It starts inside the primary opcode switch in `disInstr_X86_WRK`, covering the tail of group opcode dispatch for `F7`, `FE`, and `FF`, the complete `0F` two-byte opcode escape handled in this slice, common decode success/failure exits, and the public top-level wrapper `disInstr_X86`.

The code is not a standalone subsystem: it relies on prefix parsing, primary opcode selection, local variables, `DIP`/`DIS` macros, and the beginning of `disInstr_X86_WRK` from earlier chunks. This chunk closes the function and undefines those macros before defining the exported single-instruction translator entry point.

## APIs And Decoder Surface

The externally visible API in this chunk is:

- `DisResult disInstr_X86(IRSB* irsb_IN, const UChar* guest_code_IN, Long delta, Addr guest_IP, VexArch guest_arch, const VexArchInfo* archinfo, const VexAbiInfo* abiinfo, VexEndness host_endness_IN, Bool sigill_diag_IN)`.

`disInstr_X86` initializes file-global decoder state, calls the internal worker `disInstr_X86_WRK`, then verifies the worker's `expect_CAS` result against actual `Ist_CAS` statements added to the input IRSB.

The internal decoder surface visible in this chunk handles these primary opcode and two-byte opcode families:

- Primary `0xF7` continuation via `dis_Grp3(..., sz, ...)`, for non-byte group-3 operations begun immediately before this range.
- Primary `0xFE` via `dis_Grp4`, handling byte inc/dec group extensions.
- Primary `0xFF` via `dis_Grp5`, handling `Ev` group-5 extensions, including possible control-flow changes through `dres`.
- `0F BA` group 8 immediate bit-test operations via `dis_Grp8_Imm`.
- `0F BC/BD` `BSF` and `BSR` via `dis_bs_E_G`.
- `0F C8..CF` `BSWAP` for `EAX..EDI`, including the documented local behavior that 16-bit `bswapw` writes zero despite architectural undefinedness.
- `0F A3/B3/AB/BB` `BT`, `BTR`, `BTS`, and `BTC` via `dis_bt_G_E`.
- `0F 40..4F` `CMOVcc` via `dis_cmov_E_G`.
- `0F B0/B1` `CMPXCHG` via `dis_cmpxchg_G_E`.
- `0F C7 /1` `CMPXCHG8B`, implemented inline using a double-width compare-and-swap IR statement.
- `0F A2` `CPUID`, implemented as a dirty helper selected from `archinfo->hwcaps`.
- `0F B6/B7/BE/BF` `MOVZX` and `MOVSX` via `dis_movx_E_G`.
- `0F AF` two-operand `IMUL` via `dis_mul_E_G`.
- `0F 1F` memory-form NOP.
- `0F 80..8F` near conditional jumps via `jcc_01`.
- `0F 31` `RDTSC`, implemented through `x86g_dirtyhelper_RDTSC`.
- `0F A0/A1/A8/A9` push/pop for `%fs` and `%gs`.
- `0F 90..9F` `SETcc`, implemented inline using `mk_x86g_calculate_condition`.
- `0F A4/A5/AC/AD` `SHLD`/`SHRD` via `dis_SHLRD_Gv_Ev`.
- `0F 34` `SYSENTER` via `Ijk_Sys_sysenter`.
- `0F C0/C1` `XADD` via `dis_xadd_G_E`.
- A large MMX opcode set delegated to `dis_MMX`, plus `FEMMS`/`EMMS` through `do_EMMS_preamble`.
- `0F 01 /0` `SGDT` and `/1` `SIDT`, using `x86g_dirtyhelper_SxDT`.
- `0F 05` AMD `SYSCALL` via `Ijk_Sys_syscall`.
- `0F 0B` `UD2`, emitted as a no-decode stop at the current instruction address.

## Control Flow

The primary opcode switch reaches this chunk after prefix decoding and earlier opcode cases have already established `sz`, `sorb`, `pfx_lock`, `delta_start`, `guest_EIP_curr_instr`, and `guest_EIP_bbstart`.

Most opcode cases follow the same pattern: decode operands at the current `delta`, delegate to a helper or emit IR inline, update `delta`, emit a disassembly string through `DIP`, then `break`. Cases that detect invalid operand size, invalid ModRM form, unsupported subopcode, or failed helper decoding jump to `decode_failure`.

The `0x0F` case fetches the secondary opcode byte, increments `delta`, and enters a nested secondary switch. After a recognized secondary opcode breaks out of that nested switch, control jumps to `decode_success`. Unrecognized secondary opcodes go to `decode_failure`.

`decode_failure` emits optional diagnostic bytes when `sigill_diag` is true, writes `guest_EIP_curr_instr` to `OFFB_EIP`, emits a jump with kind `Ijk_NoDecode`, sets `dres.len = 0`, clears `*expect_CAS`, and returns immediately.

`decode_success` updates guest EIP only when `dres.whatNext == Dis_Continue`. Cases that have already ended the block, such as conditional jumps, sysenter, syscall, and UD2, leave `dres.whatNext == Dis_StopHere` and skip the normal EIP update. The final instruction length is `delta - delta_start`.

The wrapper `disInstr_X86` records the starting and ending IRSB statement counts around the worker call. It scans only newly appended statements for `Ist_CAS`. If `expect_CAS` and actual `has_CAS` disagree, it enables front-end tracing, re-disassembles the same instruction for diagnostics, prints the original statement range, and panics with a LOCK/CAS consistency error.

## State And Side Effects

The decoder mutates the global IR construction state through helpers such as `stmt`, `assign`, `putIReg`, `storeLE`, and `jmp_lit`. Visible guest-state writes include general registers, segment registers, `OFFB_EIP`, and condition-code fields `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`.

`CMPXCHG8B` is the most stateful inline translation in this chunk. It requires 32-bit operand size, memory ModRM, and `/1`. It reads expected `EDX:EAX` and desired `ECX:EBX`, emits an `IRStmt_CAS` for an 8-byte little-endian memory DCAS, writes observed memory back to `EDX:EAX` on failure, preserves them on success, and updates only ZF by copying all existing eflags and replacing the Z bit. It sets `*expect_CAS = True` so the top-level wrapper can verify that a CAS statement was emitted.

Dirty helper side effects are explicit:

- `CPUID` uses `unsafeIRDirty_0_N` with guest-state effects declaring `EAX` and `ECX` modified, `EBX` and `EDX` written, then emits a memory barrier fence.
- `RDTSC` uses `unsafeIRDirty_1_N` returning an `I64`, split into `EDX:EAX`.
- `SGDT`/`SIDT` uses `unsafeIRDirty_0_N`, declares a 6-byte memory write at the decoded address, and passes the decoded address plus suboperation number.

Other state dependencies include lazy eflags calculation (`mk_x86g_calculate_eflags_all`, `mk_x86g_calculate_condition`), address decoding with segment override (`disAMode(&alen, sorb, ...)`), instruction length accounting in `delta`, and branch result state in `dres`.

## Dependencies

This chunk depends on earlier local helpers in the same file for operand decoding, IR construction, register access, condition-code calculation, address-mode decoding, and instruction-family translation. Notable same-file helpers include `getIByte`, `getUChar`, `getUDisp32`, `getSDisp8`, `lengthAMode`, `disAMode`, `epartIsReg`, `gregOfRM`, `eregOfRM`, `nameIReg`, `nameISize`, `name_X86Condcode`, `math_BSWAP`, `dis_MMX`, `dis_SHLRD_Gv_Ev`, `jcc_01`, `jmp_lit`, and all delegated `dis_*` instruction helpers listed above.

It also depends on VEX IR constructors and enums such as `IRStmt_CAS`, `mkIRCAS`, `IRStmt_Dirty`, `IRStmt_MBE`, `IRExpr_ITE`, `Iend_LE`, `Iop_CasCmpEQ32`, `Iop_64HIto32`, `Iop_64to32`, `Ifx_Modify`, `Ifx_Write`, `Ijk_NoDecode`, `Ijk_Sys_sysenter`, and `Ijk_Sys_syscall`.

The dirty helper declarations are in `guest_x86_defs.h`, and their implementations are in `guest_x86_helpers.c`: `x86g_dirtyhelper_CPUID_sse0`, `x86g_dirtyhelper_CPUID_mmxext`, `x86g_dirtyhelper_CPUID_sse1`, `x86g_dirtyhelper_CPUID_sse2`, `x86g_dirtyhelper_CPUID_sse3`, `x86g_dirtyhelper_RDTSC`, and `x86g_dirtyhelper_SxDT`.

`disInstr_X86` relies on global variables declared near the top of the file: `guest_code`, `irsb`, `host_endness`, `guest_EIP_curr_instr`, and `guest_EIP_bbstart`. The wrapper must be called with `guest_arch == VexArchX86`; it asserts this before setting those globals.

## Risks

The chunk has high decode-surface density. A small change in `delta` advancement, operand-size gating, or ModRM validation can misdecode later bytes, report wrong instruction lengths, or incorrectly fall through to success.

`CMPXCHG8B` is especially sensitive because `*expect_CAS` drives a wrapper invariant. Any edit that emits an `IRStmt_CAS` without setting `expect_CAS`, sets `expect_CAS` before a path that later succeeds without CAS, or turns a failed decode into a successful no-CAS translation will trigger the wrapper panic or hide a LOCK-prefix semantics bug.

`disInstr_X86` re-disassembles on CAS mismatch after IR has already been appended once. That path is diagnostic and ends in `vpanic`, but it deliberately mutates the same IRSB again before aborting. Any attempt to recover from this error path would need to account for duplicated statements.

System and privileged-adjacent instructions are approximated. `SYSENTER` uses a bogus next EIP of zero and relies on the scheduler to install the continuation address. `SGDT`/`SIDT` expose host descriptor-table values with pass-through semantics. These choices are visible behavioral risks for sandboxing, determinism, and guest/host abstraction.

The CPUID helper selection assumes the `archinfo->hwcaps` values fall into the explicit chain: SSE3, SSE2, SSE1, MMXEXT, or exactly zero. Other combinations panic. This is intentional in this source but is a portability risk if new x86 capability bits are introduced without updating the condition.

Several opcode cases intentionally reject forms that may be SSE or otherwise handled elsewhere, notably MMX delegation requiring `sz == 4`. This chunk therefore depends on earlier SSE prefix/opcode handling having already consumed conflicting encodings.

`UD2` is represented as `Ijk_NoDecode` after explicitly writing EIP to the current instruction. That treats an architecturally defined invalid-opcode instruction like an undecodable instruction for dispatcher purposes; downstream exception handling must preserve the intended SIGILL behavior.

## Unresolved Cross-Chunk References

- The start of `disInstr_X86_WRK`, including prefix parsing, variable initialization, opcode fetch, and many primary opcode cases, is before line 15271.
- The byte-sized `0xF6` group-3 case and the beginning of the `0xF7` group-3 case are immediately before this chunk; this range starts at the tail of the `0xF7` handling.
- All delegated helpers such as `dis_Grp3`, `dis_Grp4`, `dis_Grp5`, `dis_Grp8_Imm`, `dis_bs_E_G`, `dis_bt_G_E`, `dis_cmov_E_G`, `dis_cmpxchg_G_E`, `dis_movx_E_G`, `dis_mul_E_G`, `dis_pop_segreg`, `dis_push_segreg`, `dis_SHLRD_Gv_Ev`, `dis_xadd_G_E`, and `dis_MMX` are defined earlier in this same file.
- Macro definitions for `DIP` and `DIS` are outside this chunk; this chunk only shows their final `#undef`.
- Dirty helper declarations and implementations are outside this file chunk, in `guest_x86_defs.h` and `guest_x86_helpers.c`.
- The meaning of `expect_CAS` is documented in the comment immediately before `disInstr_X86_WRK`, outside this requested line range, and enforced in `disInstr_X86` inside this chunk.


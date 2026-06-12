# Research: sources/valgrind/VEX/priv/guest_amd64_toIR.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_83f5a9e59614_0001: lines 1-7803
- chunk_9fadff01607f_0002: lines 7804-15069
- chunk_7b02f1a401a5_0003: lines 15070-22333
- chunk_1bc63185d65f_0004: lines 22334-29165
- chunk_f20e75c64226_0005: lines 29166-32703

## Synthesized Findings

### chunk_83f5a9e59614_0001 lines 1-7803

# Chunk Research: chunk_83f5a9e59614_0001

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`
Line range: 1-7803

## Scope

This chunk covers the beginning of Valgrind VEX's AMD64 guest-to-IR translator. It includes file-level notes and limitations, global translator state, local IR-construction helpers, prefix/escape/register/addressing helpers, integer ALU/group decoders, string/REP helpers, x87 floating-point translation, and the beginning of MMX translation.

The chunk starts at the file banner and ends inside `dis_MMX()`, specifically while handling the `PUNPCKH*` MMX switch cases. The top-level instruction decoder, later SSE/AVX/system instruction handlers, the end of `dis_MMX()`, and the public basic-block translation entry points are outside this chunk.

## APIs And Data Structures

- File-global translator context:
  - `host_endness` records host endianness for sub-register and vector lane accesses.
  - `guest_code`, `guest_RIP_bbstart`, and `guest_RIP_curr_instr` describe the current guest byte stream and RIP.
  - `irsb` is the active output IR superblock.
  - `guest_RIP_next_assumed` and `guest_RIP_next_mustcheck` track guessed next-RIP values for RIP-relative addressing.
- IR construction helpers wrap VEX APIs: `newTemp()`, `stmt()`, `assign()`, `unop()`, `binop()`, `triop()`, `mkexpr()`, integer/vector constants, `storeLE()`, `loadLE()`, `mkSizedOp()`, `doScalarWidening()`, and `putGuarded()`.
- Guest-state offset macros map `VexGuestAMD64State` fields for integer registers, `RIP`, segment base constants, flag thunk fields, x87 state, SSE rounding, YMM registers, emulation notes, client-request fields, and no-redirection address.
- Instruction-byte helpers read little-endian immediates/displacements from `guest_code`, sign-extend them, map byte sizes to `IRType`, and construct size masks.
- `Prefix` is a bitmask summary of AMD64 prefixes, including ASO, `0x66`, REX bits, LOCK, F2/F3, segment overrides, VEX, VEX.L, and inverted VEX.vvvv. Helpers validate and query these bits.
- `Escape` enumerates opcode-map escapes `ESC_NONE`, `ESC_0F`, `ESC_0F38`, and `ESC_0F3A`; use sites are later in the file.
- Integer register APIs decode AMD64 register names, offsets, reads, and writes for RAX/RDX special cases, G/E ModRM fields, REX.B/REX.R/REX.X extensions, VEX.vvvv, and high-byte irregular registers `%ah/%ch/%dh/%bh`.
- Vector register helpers access XMM/YMM whole registers and 16/32/64/128-bit lanes by guest-state offsets. `putYMMRegLoAndZU()` writes a low XMM-sized value and zeroes the upper YMM lane.
- `casLE()` emits an IR-level little-endian compare-and-swap and a side exit back to `guest_RIP_curr_instr` on failure.
- Flag helpers build and consume VEX's AMD64 lazy-flag thunk in `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP`, including C calls to `amd64g_calculate_rflags_all`, `amd64g_calculate_condition`, and `amd64g_calculate_rflags_c`.
- Decoder helpers in this chunk include:
  - ALU/move/sign-extension helpers: `dis_op2_E_G()`, `dis_op2_G_E()`, `dis_mov_E_G()`, `dis_mov_G_E()`, `dis_op_imm_A()`, `dis_movx_E_G()`.
  - Arithmetic group helpers: `dis_Grp1()`, `dis_Grp2()`, `dis_Grp3()`, `dis_Grp4()`, `dis_Grp5()`, `dis_Grp8_Imm()`.
  - Multiply/divide helpers: `codegen_div()`, `codegen_mulL_A_D()`, `dis_mul_E_G()`, `dis_imul_I_E_G()`.
  - Bit-count helpers: `gen_POPCOUNT()`, `gen_LZCNT()`, `gen_TZCNT()`.
  - String/REP helpers: `dis_MOVS()`, `dis_LODS()`, `dis_STOS()`, `dis_CMPS()`, `dis_SCAS()`, `dis_string_op()`, and `dis_REP_op()`.
  - x87 entry: `dis_FPU()`.
  - MMX entry and helpers: `do_MMX_preamble()`, `do_EMMS_preamble()`, `getMMXReg()`, `putMMXReg()`, `dis_MMXop_regmem_to_reg()`, `dis_MMX_shiftG_byE()`, `dis_MMX_shiftE_imm()`, and the visible beginning of `dis_MMX()`.

## Control Flow

The visible helpers are lower-level building blocks called by later top-level decoder logic. Most functions receive a byte-stream `delta`, decode ModRM/SIB/immediates, emit VEX IR statements into `irsb`, print disassembly under `VEX_TRACE_FE`, and return the advanced `delta` or set a decode-ok flag.

Address decoding flows through `disAMode()` and `disAVSIBMode()`. `disAMode()` classifies ModRM/SIB forms, handles base/index/scale/displacement, implements RIP-relative addressing by recording a next-RIP guess for later validation, applies address-size override truncation, and applies FS/GS base additions when the ABI says those bases are constant. `lengthAMode()` mirrors the address-mode length calculation for callers that need to find immediates after an address.

Integer binary operation helpers split on whether the E operand is a register or memory. Register destinations use `putIReg*()`; memory destinations use `storeLE()` or, with LOCK, `casLE()` retry side exits. Carrying operations route through `helper_ADC()` or `helper_SBB()`, and ADCX/ADOX route through `helper_ADCX_ADOX()`. Logic and arithmetic update the lazy flag thunk rather than eagerly materializing all flags.

Group decoders use the ModRM `/reg` field:

- Group 1 translates immediate ADD/OR/ADC/SBB/AND/SUB/XOR/CMP to register or memory destinations.
- Group 2 translates shifts, rotates, and rotate-through-carry. Regular shifts widen to 64-bit IR to keep shift amounts within IR-defined ranges; RCL/RCR call helper functions twice, once for value and once for flags.
- Group 3 translates TEST, NOT, NEG, MUL, IMUL, DIV, and IDIV.
- Group 4 handles byte INC/DEC.
- Group 5 handles word/qword INC/DEC, indirect CALL/JMP, and PUSH. CALL/JMP update `DisResult`, write `RIP`, and emit stack red-zone `AbiHint` for calls.
- Group 8 handles immediate BT/BTS/BTR/BTC, including LOCKed memory CAS for modifying forms and C flag update by copying old flags plus the selected bit.

String operations compute increments from `DFLAG` and operand size, use RCX or ECX under ASO in REP forms, emit a zero-count exit to the next instruction, decrement the count, run one string operation, and then either loop to the same RIP or exit based on condition-code evaluation for REPE/REPNE-style operations.

`dis_FPU()` dispatches x87 opcodes `0xD8` through `0xDF`, using `first_opcode` and ModRM to choose memory versus register-stack forms. It emits arithmetic, comparisons, loads/stores, stack push/pop, conditional moves, transcendental functions, x87 environment/control/status save-restore helpers, 80-bit load/store helpers, and integer conversion paths. Decode failure sets `*decode_ok = False` and returns the current delta.

The visible `dis_MMX()` starts by calling `do_MMX_preamble()` for all MMX instructions it handles, then switches on the MMX opcode after the `0F` escape. This chunk covers MOVD/MOVQ, packed add/sub/saturating add/sub, multiply, PMADDWD, comparisons, and pack instructions; it ends mid-switch before the rest of MMX handling.

## State And Invariants

- The translator is explicitly stateful and not multi-thread safe: helpers depend on file-static `irsb`, guest byte pointers, current RIP, host endianness, and RIP-relative checking state.
- Most sub-register and vector lane offset helpers assert `host_endness == VexEndnessLE`; the code assumes little-endian guest-state layout for partial writes and lane extraction.
- 32-bit integer register writes zero-extend to the containing 64-bit guest register, while 8- and 16-bit writes update sub-register offsets without zeroing the whole register.
- High-byte 8-bit registers are only available when no REX prefix is present and the low 3-bit register encoding is 4 through 7.
- `Prefix` values must carry the `PFX_EMPTY` high-byte marker. The code assumes at most one segment override, no simultaneous F2 and F3 on well-formed prefixes, and zero REX extension bits when REX is absent.
- LOCKed memory read-modify-write helpers rely on `casLE()` and retry by exiting to `guest_RIP_curr_instr`. The file header notes the retry jump currently uses `Ijk_Boring`, even though `Ijk_NoRedir` would be semantically cleaner.
- Lazy flag state must be written consistently as 64-bit values to `OFFB_CC_*`. The file TODO calls out that this is not systematically checked.
- x87 stack state uses `FTOP` plus `FPREG[8]` and `FPTAG[8]`; nonzero tags mean non-empty. Many reads return QNaN for empty registers, and `put_ST()` writes QNaN on stack overflow-like writes to already-full slots.
- MMX registers alias the low 64 bits of `FPREG[0..7]`; MMX instructions set x87 tags valid and `FTOP` to zero, while EMMS sets all tags empty and `FTOP` to zero.
- Dirty helpers declare memory and guest-state effects through `IRDirty` fields so VEX can track side effects.

## Dependencies

- Public VEX headers provide basic types, IR constructors/types, guest AMD64 state layout, `IRSB`, `IRTemp`, `IRExpr`, `IRStmt`, `IRDirty`, `DisResult`, and jump kinds.
- `main_util.h` and `main_globals.h` provide assertions, tracing flags, printing, zeroing, and panic utilities used throughout.
- `guest_generic_bb_to_IR.h` supplies common guest-to-IR interfaces including `DisResult`.
- `guest_generic_x87.h` and `guest_amd64_defs.h` supply AMD64/x87 helper declarations, condition-code constants, flag masks/shifts, emulation-note types, and helper functions.
- `guest_generic_sse.h` is included inside the IR helper section and likely contributes generic SSE translation helpers/macros used later in the same translation unit.
- Clean helper calls in this chunk include flag evaluators, RCL/RCR calculators, `amd64g_check_fldcw`, `amd64g_create_fpucw`, `amd64g_calculate_FXAM`, `x86amd64g_calculate_FXTRACT`, `amd64g_calculate_mmx_pmaddwd`, and `amd64g_calculate_mmx_psadbw`.
- Dirty helper calls include FINIT, FLDENV/FSTENV, FRSTOR/FNSAVE variants, 80-bit float load/store, and other x87 state/environment operations.
- ABI behavior depends on `VexAbiInfo`, especially stack red-zone size and whether FS/GS are assumed constant.

## Risks

- The chunk contains many architecture corner cases encoded manually: REX high-byte interactions, ASO behavior, RIP-relative next-RIP guesses, SIB special cases for RSP/RBP/R12/R13, and operand-size overrides. Small changes can silently corrupt address or register selection.
- FS/GS segment override handling is only implemented when `VexAbiInfo` allows constant FS/GS bases; otherwise translation panics as unimplemented. Other segment overrides are ignored in 64-bit mode.
- RIP-relative addressing depends on a later top-level check of `guest_RIP_next_assumed`; this chunk sets the expectation but does not contain the validation.
- LOCK retry exits use `Ijk_Boring` by design debt documented in the file header, so instrumentation redirection could affect retry semantics.
- x87 behavior is deliberately approximate. The file-level TODO and inline comments mention 64-bit arithmetic only, incomplete exception behavior, fake/default rounding in many operations, C1 handling forced to zero in comparisons, and COMIP/UCOMIP conflation.
- Some x87 environment helpers for `have66(pfx)` variants appear to pass different helper arguments than the non-66 variants; correctness depends on helper signatures outside this chunk.
- Integer divide uses VEX div/mod ops but this chunk does not show explicit divide-error exception modeling.
- REP translation assumes the instruction is the last one in the basic block and emits explicit loop/exit jumps. Correctness depends on the top-level decoder enforcing that shape.
- MMX handling is incomplete at the chunk boundary. The visible `dis_MMX()` switch has no closing decode-failure path or return in this chunk.
- Many helper functions return `delta` on decode failure after partially reading bytes but before top-level recovery is visible, so consumers must honor the decode-ok flag.

## Unresolved Cross-Chunk References

- The top-level prefix scanner, escape decoder, instruction dispatch, `bbToIR_AMD64` entry point, and validation of `guest_RIP_next_mustcheck` are outside this chunk.
- `dis_MMX()` continues after line 7803 with the rest of MMX switch cases, its `mmx_decode_failure` label, final `decode_ok` handling, and return path.
- SSE, AVX, VEX-encoded instruction handling, system instructions, special Valgrind instruction preamble handling, and final exported translator functions are later in the file.
- Helper implementations declared in `guest_amd64_defs.h` and used through C calls or dirty helpers live in other source files, especially AMD64 helper code.
- The full semantics of `DisResult`, block-chaining decisions, instruction-boundary constraints for REP, and emulation-warning dispatch depend on code outside this chunk.


### chunk_9fadff01607f_0002 lines 7804-15069

# Chunk Research: chunk_9fadff01607f_0002

Source path: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`
Line range: 7804-15069

## Scope

This chunk is a large middle slice of the AMD64-to-VEX IR translator. It starts inside the tail of `dis_MMX`, covers scalar integer helpers, bit operations, conditional moves, atomic-ish read/modify/write instruction generators, segment-register stubs, return generation, generic SSE/SSE2 helper routines, MXCSR and XSAVE/FXSAVE/XRSTOR/FXRSTOR support, and then enters the noinline `dis_ESC_0F__SSE2` opcode decoder. The range ends mid-implementation of opcode `0F F5` (`PMADDWD`) inside that decoder.

The chunk is executable translator logic, not runtime guest code. Its APIs are all file-local `static` helpers that emit VEX IR statements, temporaries, loads, stores, dirty helper calls, guarded exits, and guest-state writes.

## APIs And Helpers Defined

- MMX tail of `dis_MMX`: completes handling for unpack, logical, packed-shift, immediate-shift, and `maskmovq` opcodes, then sets `*decode_ok` or returns failure.
- Double-shift helpers: `shiftL64_with_extras`, `shiftR64_with_extras`, and `dis_SHLRD_Gv_Ev` implement `SHLD/SHRD` style double-width shifts for 16/32/64-bit operands and flag thunk generation.
- Bit-test helpers: `BtOp`, `nameBtOp`, and `dis_bt_G_E` implement `BT/BTS/BTR/BTC`; `dis_bs_E_G` implements `BSF/BSR`.
- Integer/control helpers: `codegen_xchg_rAX_Reg`, `codegen_SAHF`, `codegen_LAHF`, `dis_cmpxchg_G_E`, `dis_cmov_E_G`, `dis_xadd_G_E`, `dis_mov_S_E`, and `dis_ret`.
- Generic SSE dispatch helpers: `requiresRMode`, `dis_SSE_E_to_G_all[_wrk/_invG]`, low-lane binary/unary variants, `dis_SSEint_E_to_G`, `findSSECmpOp`, `dis_SSE_cmp_E_to_G`, `dis_SSE_shiftG_byE`, and `dis_SSE_shiftE_imm`.
- SSE state helpers: `get_sse_roundingmode`, `put_sse_roundingmode`, vector break-up and construction helpers for `V128`, `V256`, 32/64-bit lanes, and 16-bit lane packing.
- SSSE3/SSE math helpers visible before later decoders: `dis_PMULHRSW_helper`, `dis_PSIGN_helper`, `math_PABS_*`, `math_PALIGNR_XMM`, unpack/shuffle/blend/multiply/add-sub helper families, PSHUFW/PSHUFD decoders, conversion decoders, `math_PSLLDQ`, `math_PSRLDQ`, `math_PINSRW_128`, and `math_PSADBW_*`.
- Alignment and lock helpers: `gen_SIGNAL_if_not_XX_aligned` plus 16/32/64 wrappers, and `can_be_used_with_LOCK_prefix`.
- MXCSR and extended-state helpers: `dis_STMXCSR`, `dis_LDMXCSR`, `gen_XSAVE_SEQUENCE`, `dis_XSAVE`, `dis_FXSAVE`, `gen_XRSTOR_SEQUENCE`, `dis_XRSTOR`, and `dis_FXRSTOR`.
- Mask/movemask helpers: `dis_MASKMOVDQU`, `dis_MOVMSKPS_128`, `dis_MOVMSKPS_256`, `dis_MOVMSKPD_128`, and `dis_MOVMSKPD_256`.
- Top-level partial API: `dis_ESC_0F__SSE2` begins at line 12447 and decodes many `0F xx` SSE/SSE2/MMX-extension opcodes through a visible partial `case 0xF5`.

## Control Flow

Most helpers follow the translator pattern: read opcode/modrm bytes from `guest_code` through `getUChar`, decode register vs memory with `epartIsReg`, call `disAMode` for effective addresses, emit IR with `assign`, `stmt`, `loadLE`, `storeLE`, guest register accessors, and return the advanced `delta`.

The visible `dis_MMX` tail uses a `switch (opc)` with strict prefix/size checks and a shared `mmx_decode_failure` label. Successful cases delegate to MMX helpers or inline `maskmovq`; failure sets `*decode_ok = False`, while success sets it true.

`dis_SHLRD_Gv_Ev` computes `SHLD/SHRD` by combining G and E operands into an effective double-width value. For 16/32-bit forms it constructs a 64-bit temporary manually; for 64-bit forms it uses the extra-bit shift helpers. It also computes a one-bit-less "subshift" value for carry/overflow flag derivation via `setFlags_DEP1_DEP2_shift`.

`dis_bt_G_E` has two important paths. Register destinations are copied to a temporary location on the guest stack, using a 288-byte red-zone-aware RSP adjustment, so the common byte-addressed bit logic can be reused. Memory destinations operate directly on the calculated byte address. For modifying forms, it writes via normal store or `casLE` when LOCK is valid; it then preserves OSZAP flags and updates carry from the fetched bit.

`dis_bs_E_G` loads the source, sets Z based on whether it is zero, and leaves the destination unchanged when the source is zero. For nonzero sources it uses `CtzNat64` for BSF or `63 - ClzNat64` for BSR after widening.

`dis_cmpxchg_G_E` and `dis_xadd_G_E` each split into register, unlocked memory, and locked memory paths. The locked memory paths emit CAS-style IR (`IRStmt_CAS` or `casLE`) and use the old memory value for flags and register results.

The SSE generic helpers abstract common register/memory flows for full-vector, low-32, low-64, unary, integer, compare, and packed-shift instructions. The compare path maps an immediate predicate to `(preZero, preSwap, op, postNot)` and then rewrites the IR op for scalar vs packed and 32-bit vs 64-bit lanes.

`gen_SIGNAL_if_not_XX_aligned` emits guarded exits to the current instruction RIP when required alignment is violated, using SIGBUS on ABI configurations that request it and SIGSEGV otherwise. `dis_XSAVE`, `dis_FXSAVE`, `dis_XRSTOR`, and `dis_FXRSTOR` use this for architectural alignment requirements before emitting save/restore sequences.

`dis_ESC_0F__SSE2` is a large opcode switch. Visible cases cover moves (`MOVUPS/UPD`, `MOVSS/SD`, `MOVL/HPS/PD`, `MOVAPS/APD`, `MOVD/Q`, `MOVNT*`), prefetch, conversions among integer/MMX/XMM/F32/F64 forms, ordered/unordered scalar compares, movemask, floating-point vector/scalar arithmetic and min/max/sqrt/reciprocal estimates, packed integer unpack/pack/compare/add/sub/mul/shift/logical operations, shuffle/extract/insert operations, `LDMXCSR/STMXCSR`, save/restore state, and mixed MMX-class SSE1/SSE2 opcodes.

## State And Data Effects

- Guest integer registers are read/written through `getIReg*`, `putIReg*`, `getIRegG/E`, and `putIRegG/E`, including architectural zero-extension behavior for 32-bit writes.
- MMX and XMM/YMM state is read/written via `getMMXReg`, `putMMXReg`, `getXMMReg`, lane accessors, `putXMMReg`, and `putYMMReg*`. Some MMX-class opcodes call `do_MMX_preamble`, while comments document exceptions such as some non-temporal stores.
- Guest flags are represented through `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`. Helpers either install normal arithmetic flag thunks or explicitly materialize copied flag values for `BT`, `BSF/BSR`, `SAHF/LAHF`, and COMI/UCOMI.
- Guest memory is accessed through generated little-endian loads/stores. Atomic or locked paths use `casLE` or `IRStmt_CAS`; non-temporal stores are modelled as ordinary stores.
- RSP is temporarily modified by `dis_bt_G_E` for register bit-test destinations, then restored. `dis_ret` pops RIP from stack, adjusts RSP by `8 + imm`, emits red-zone ABI hinting, and marks the block as a return jump.
- SSE rounding state lives in `OFFB_SSEROUND`. MXCSR load/store is partial: only the rounding mode is represented, with helper calls `amd64g_create_mxcsr` and `amd64g_check_ldmxcsr`; unsupported MXCSR bits can cause emulation-warning side exits.
- XSAVE/FXSAVE write x87, MXCSR, XMM, and AVX upper halves according to an RFBM mask. XRSTOR/FXRSTOR reset selected components to architectural initial state and then conditionally restore from memory based on `xstate_bv`.
- Dirty helpers are used for complex x87/MXCSR save-restore and for helper calculations such as `amd64g_calculate_mmx_psadbw`. Their memory and guest-state effects are annotated with `mFx`, `mAddr`, `mSize`, and `fxState`.

## Dependencies

- Core IR construction APIs and globals from earlier in the file: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU*`, `binop`, `unop`, `triop`, `loadLE`, `storeLE`, `narrowTo`, `widenUto64`, `widenSto64`, `szToITy`, and `guest_RIP_curr_instr`.
- Prefix and ModRM helpers from earlier chunks: `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveNo66noF2noF3`, `haveLOCK`, `haveF2orF3`, `gregOfRexRM`, `eregOfRexRM`, `gregLO3ofRM`, `eregLO3ofRM`, and `epartIsReg`.
- Addressing and ABI helpers: `disAMode`, `handleAddrOverrides`, `make_redzone_AbiHint`, `jmp_treg`, and `VexAbiInfo` fields for red-zone size and misalignment signal choice.
- Guest-state offsets and condition-code constants: `OFFB_CC_*`, `OFFB_RIP`, `OFFB_SSEROUND`, `OFFB_FTOP`, `OFFB_FPREGS`, `OFFB_FPTAGS`, `OFFB_FPROUND`, `OFFB_FC3210`, `AMD64G_CC_*`, and `AMD64Cond*`.
- VEX IR operation coverage is central. The chunk depends on many scalar, vector, conversion, lane extraction, lane insertion, compare, arithmetic, shift, CAS, guarded-load/store, and dirty-helper IR operations being available and type-correct.
- External helper functions declared elsewhere include `amd64g_create_mxcsr`, `amd64g_check_ldmxcsr`, `amd64g_dirtyhelper_XSAVE_COMPONENT_0`, `amd64g_dirtyhelper_XSAVE_COMPONENT_1_EXCLUDING_XMMREGS`, `amd64g_dirtyhelper_XRSTOR_COMPONENT_0`, `amd64g_dirtyhelper_XRSTOR_COMPONENT_1_EXCLUDING_XMMREGS`, and `amd64g_calculate_mmx_psadbw`.
- Later and earlier chunks provide callers into these helpers, the beginning of `dis_MMX`, the end of `dis_ESC_0F__SSE2`, and AVX/SSE3/SSE4 decoders that reuse many math helpers defined here.

## Risks And Invariants

- Instruction length accounting is fragile. Many paths return `delta + 1`, `delta + alen`, or consume an immediate byte after `disAMode`; an off-by-one changes the next decoded instruction.
- Prefix and size checks are part of the ISA contract. The decoder intentionally accepts some redundant REX.W encodings and rejects or falls through on others; simplifying these checks can break real binaries or invalid-instruction behavior.
- Register vs memory semantics differ for several SSE scalar moves. For example `MOVSS/MOVSD` may preserve upper lanes for register sources but zero them for memory sources; aligned moves must fault before memory access if misaligned.
- Flag behavior is hand-modelled in several places. `BT` deliberately preserves OSZAP based on observed Skylake behavior while updating C; `BSF/BSR` force undefined flags to zero and preserve destination on zero source; COMI/UCOMI writes only the relevant condition bits. These are easy to regress.
- LOCK handling must remain constrained to memory destinations. Some helpers reject F2/F3 unless paired with LOCK for specific atomic forms; `can_be_used_with_LOCK_prefix` duplicates ISA validation logic for broader decoder use.
- `dis_bt_G_E`'s stack scratch slot relies on `vbi->guest_stack_redzone_size == 128` and restores RSP on all register-destination paths. Any added side exit between adjustment and restore would be risky.
- XSAVE/XRSTOR support is intentionally incomplete: the simulated XCR0 is assumed to be `7`, compacted XSAVE is rejected, and FPU IP/DP details are described as approximated. Changes must preserve the documented "good enough" limitations.
- Rounding mode handling has known approximations. Several vector FP helpers use `get_FAKE_roundingmode()` with `XXXROUNDINGFIXME` comments, while scalar and conversion paths often use `get_sse_roundingmode()`.
- Dirty-helper annotations matter for Memcheck and optimization correctness. Incorrect memory/state effect declarations can hide undefinedness flow or reorder guest-state interactions.
- The chunk contains comments noting missing test cases or fallthroughs for some register forms (`MOVSS` store reg-reg, `MOVQ` XMM reg form, etc.). Those are unresolved behavior surfaces, not accidental omissions.

## Unresolved Cross-Chunk References

- The chunk begins inside `dis_MMX`; the opcode switch setup and earlier MMX cases are in the previous chunk. The visible first line is a continuation of a prior case.
- `dis_ESC_0F__SSE2` continues past line 15069. The visible range ends inside `case 0xF5` before the register/memory operand handling for `PMADDWD` completes, and before the decoder's `decode_success` / failure labels and final return logic.
- Many helpers defined here are consumed by later SSE3, SSSE3, SSE4, and AVX decoder chunks; this report only covers definitions and uses visible in this range.
- Full opcode coverage for `dis_ESC_0F__SSE2` requires the next chunk, including opcodes after `0F F5` and any final default/failure handling.
- Earlier chunks define foundational register naming/access, prefix decoding, MMX preamble state, flag helpers, addressing helpers, and global translator state used throughout this range.
- Exact architectural behavior for helper calls such as MXCSR creation/checking, x87 component save/restore, and MMX PSADBW calculation is outside this chunk in guest helper implementations.


### chunk_7b02f1a401a5_0003 lines 15070-22333

# Chunk Research: chunk_7b02f1a401a5_0003

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`  
Line range: 15070-22333

## Scope

This chunk begins inside the tail of `dis_ESC_0F__SSE2` and then covers complete top-level decoders and helpers for SSE3, SSSE3, SSE4, much of the one-byte AMD64 opcode decoder `dis_ESC_NONE`, `math_BSWAP`, and the beginning of the two-byte `0F` opcode decoder `dis_ESC_0F`. The chunk ends mid-case in `dis_ESC_0F`, during the setup and flag-update part of the `0F C7 /1` CMPXCHG8B/CMPXCHG16B translation.

## APIs and Entry Points

- `dis_ESC_0F__SSE3(Bool* decode_OK, const VexAbiInfo* vbi, Prefix pfx, Int sz, Long deltaIN)` decodes SSE3 legacy `0F` opcodes such as `movsldup`, `movshdup`, `movddup`, `haddps/pd`, `hsubps/pd`, `addsubps/pd`, and `lddqu`.
- `dis_ESC_0F38__SupSSE3(...)` handles SSSE3 `0F 38` opcodes, including `pshufb`, horizontal add/sub families, `pmaddubsw`, `psign*`, `pmulhrsw`, and `pabs*`, with both XMM and MMX variants.
- `dis_ESC_0F3A__SupSSE3(...)` handles SSSE3 `0F 3A` immediate opcodes, notably `palignr` for XMM and MMX.
- `dis_ESC_0F__SSE4(...)` handles selected prefixed `0F` opcodes for POPCNT/TZCNT/LZCNT, gated by prefix, operand size, and `archinfo->hwcaps`.
- `dis_ESC_0F38__SSE4(...)` handles SSE4 `0F 38` opcodes, including blend/test, sign/zero-extension moves, vector min/max/multiply/pack, `phminposuw`, AES, and CRC32.
- `dis_ESC_0F3A__SSE4(...)` handles SSE4 `0F 3A` immediate opcodes: rounding, explicit blends, extract/insert, dot product, `mpsadbw`, `pclmulqdq`, string comparison instructions, and `aeskeygenassist`.
- `dis_ESC_NONE(DisResult* dres, Bool* expect_CAS, const VexArchInfo* archinfo, const VexAbiInfo* vbi, Prefix pfx, Int sz, Long deltaIN)` is the main one-byte opcode decoder for many integer, control-flow, string, stack, flag, I/O, x87, and TSX-like instructions.
- `math_BSWAP(IRTemp t1, IRType ty)` builds IR for byte-swap on 16/32/64-bit integer values.
- `dis_ESC_0F(...)` begins the two-byte opcode decoder, covering system-ish opcodes, timing/CPUID helpers, NOP/CET/MPX placeholders, conditional moves/jumps/sets, bit operations, shifts, sign/zero extension, XADD, CMPXCHG, and the start of CMPXCHG8B/16B.

## Local Helper APIs

- SSE3 helpers:
  - `dis_MOVDDUP_128`, `dis_MOVDDUP_256`
  - `dis_MOVSxDUP_128`, `dis_MOVSxDUP_256`
  - `math_HADDPS_128`, `math_HADDPD_128`
- SSSE3 helpers:
  - `math_PSHUFB_XMM`, `math_PSHUFB_YMM`
  - `dis_PHADD_128`, `dis_PHADD_256`
  - `math_PMADDUBSW_128`, `math_PMADDUBSW_256`
- SSE4/AVX helper set visible here:
  - `math_PBLENDVB_256`, `dis_VBLENDV_128`, `dis_VBLENDV_256`
  - `finish_xTESTy`, `dis_xTESTy_128`, `dis_xTESTy_256`
  - `dis_VCVTPH2PS`
  - many `dis_PMOV...` sign/zero extension helpers for byte/word/dword to wider lanes
  - `dis_PHMINPOSUW_128`
  - `dis_AESx`, `dis_AESKEYGENASSIST`
  - `dis_PEXTRW`, `dis_PEXTRD`, `dis_PEXTRQ`, `dis_PEXTRB_128_GtoE`, `dis_EXTRACTPS`
  - `math_CTZ32`, `dis_PCMPISTRI_3A`, `dis_PCMPxSTRx`
  - `math_PINSRB_128`, `math_PINSRD_128`, `math_PINSRQ_128`, `math_INSERTPS`
  - `math_DPPD_128`, `math_DPPS_128`, `math_PCLMULQDQ`

These helpers are all static and build VEX IR directly through `newTemp`, `assign`, `mkexpr`, `binop`, `triop`, `loadLE`, `storeLE`, guest register accessors, and dirty/clean helper calls.

## Control Flow

The top-level decoders follow a common pattern: initialize `*decode_OK = False`, read an opcode byte from `deltaIN`, increment `delta`, switch on `opc`, validate prefixes and operand size, then either generate IR and jump to `decode_success` or fall through to failure. Failures generally return `deltaIN`, allowing a higher-level dispatcher to try a different extension decoder.

The vector decoders split ModRM handling into register and memory paths. Register paths read XMM/YMM/MMX or integer registers via `eregOfRexRM`, `gregOfRexRM`, and related helpers, while memory paths call `disAMode`, sometimes with an `xtra` immediate-byte count, then `loadLE`/`storeLE`. Many legacy SSE memory paths call `gen_SIGNAL_if_not_16_aligned`; AVX forms often skip legacy alignment traps and zero the high YMM lane through `putYMMRegLoAndZU`.

`dis_ESC_NONE` is mostly direct-return, not `decode_OK` based. Each successful case returns the advanced `delta`; `decode_failure` returns `deltaIN`. Cases that terminate a basic block update `dres` with `jmp_lit`, `jmp_treg`, `jcc_01`, `dis_ret`, or `dis_REP_op`, and assert `Dis_StopHere`.

`dis_ESC_0F` starts with ordinary integer/system two-byte opcodes. Some opcodes fall through intentionally into later extension decoders outside this chunk. For example, `F3 0F BC` and `F3 0F BD` become TZCNT/LZCNT only when BMI/LZCNT capability is present, so this function breaks out to allow `dis_ESC_0F__SSE4` to decode them.

## State and Side Effects

- Guest SIMD state is read and written through XMM/YMM/MMX helpers. AVX 128-bit destinations usually zero-upper with `putYMMRegLoAndZU`; full 256-bit helpers use `putYMMReg`.
- Integer register state is accessed through `getIReg*`, `putIReg*`, `getIRegE/G`, `putIRegE/G`, and REX-aware helpers.
- Flags are represented via the AMD64 condition-code thunk fields `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`. POPCNT/TZCNT/LZCNT, PTEST/VTEST, string comparisons, flag push/pop, CMC/CLC/STC, XTEST, and CMPXCHG8B/16B all explicitly update these fields.
- Direction, ID, and AC flags use separate guest-state fields `OFFB_DFLAG`, `OFFB_IDFLAG`, and `OFFB_ACFLAG`, notably in PUSHF/POPF/IRET and CLD/STD.
- Stack instructions update `RSP` before or after memory operations according to AMD64 semantics. The `push %rsp` path captures the old register value before decrementing RSP; `pop m64` increments RSP before computing the destination effective address.
- Memory-side atomicity is represented with `casLE` for XCHG memory and `IRStmt_CAS` for CMPXCHG8B/16B; these paths set `*expect_CAS = True`.
- Dirty helpers model privileged/host-dependent or hard-to-express operations: AES, AESKEYGENASSIST, PCMPxSTRx, CRC32, port I/O, CPUID, RDTSC/RDTSCP, SGDT/SIDT, and PHMINPOSUW.
- System/control-flow instructions update `guest_RIP_next_mustcheck` and `guest_RIP_next_assumed` where precise next-RIP state matters, such as `syscall` and the `xbegin` emulation.

## Dependencies

This chunk depends heavily on earlier file-local infrastructure:

- Prefix predicates and REX/VEX readers: `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveF2orF3`, `haveLOCK`, `getRexW`, `getVexNvvvv`, `getVexL`, etc.
- Address decoding and disassembly text: `disAMode`, `lengthAMode`, `segRegTxt`, `clearSegBits`, `DIP`.
- Register accessors and lane helpers for integer, MMX, XMM, and YMM state.
- Vector decomposition/recomposition helpers: `breakupV128to32s`, `breakupV128to64s`, `breakupV256toV128s`, `breakupV256to64s`, `mkV128from32s`, and related constructors.
- Existing math helpers outside the chunk: `math_ADDSUBPD_128`, `math_ADDSUBPS_128`, `math_PALIGNR_XMM`, `math_PABS_XMM/MMX`, `math_PBLENDVB_128`, `math_BLENDPS_128`, `math_BLENDPD_128`, `math_PBLENDW_128`, `math_PMULDQ_128`, `math_MPSADBW_128`, and others.
- Dirty helper symbols in the AMD64 guest helper layer, such as `amd64g_dirtyhelper_AES`, `amd64g_dirtyhelper_PCMPxSTRx`, `amd64g_calc_crc32*`, `amd64g_dirtyhelper_CPUID_*`, and `amd64g_dirtyhelper_RDTSC/RDTSCP`.
- Architecture feature bits in `archinfo->hwcaps`, especially BMI, LZCNT, AVX, AVX2, CX16, RDTSCP, F16C, RDRAND, RDSEED.

## Instruction Coverage Highlights

- Tail of SSE2 in this chunk finishes `psadbw`, `maskmovq/maskmovdqu`, packed subtract/add byte/word/dword/qword cases.
- SSE3 handles duplicate moves, horizontal floating add/sub, add-sub alternation, and unaligned load `lddqu`.
- SSSE3 covers byte shuffle, horizontal packed integer operations, multiply-add unsigned/signed bytes, sign control, high-rounding multiply, absolute value, and `palignr`.
- SSE4 `0F` covers POPCNT plus capability-gated TZCNT/LZCNT.
- SSE4 `0F38` covers blends, PTEST, packed sign/zero extension moves, PMULDQ, PCMPEQQ/PCMPGTQ, MOVNTDQA, PACKUSDW, signed/unsigned min/max families, PMULLD, PHMINPOSUW, AES round/imc instructions, and CRC32.
- SSE4 `0F3A` covers round/blend/extract/insert/dot-product/string/AES-keygen immediate forms and PCLMULQDQ.
- `dis_ESC_NONE` covers one-byte arithmetic, compare/test, push/pop, sign-extension, conditional jumps, group opcodes, xchg, mov, segment move, lea, nop/pause, stack frame ops, interrupts, string ops with REP/REPE/REPNE, immediate moves, shifts, returns, TSX stubs, x87 dispatch, loops, port I/O, direct calls/jumps, flag manipulation, and group 3/4/5 dispatch.
- `dis_ESC_0F` begins two-byte system and integer opcode handling: SGDT/SIDT, XGETBV, XEND/XTEST stubs, RDTSCP, SYSCALL, UD2, prefetch, CET NOPs, RDTSC, CMOVcc, Jcc near, SETcc, MPX placeholders, CPUID, BT/BTS/BTR/BTC, SHLD/SHRD, IMUL, CMPXCHG, MOVZX/MOVSX, XADD, and partial CMPXCHG8B/16B.

## Risks and Edge Cases

- Several comments explicitly flag incomplete or questionable behavior: PCMPEQQ/PCMPGTQ and some min/max translations say memory alignment checks are missing; AES memory alignment is questioned; `VCVTPH2PS` says alignment is uncertain.
- Floating horizontal and dot-product math uses `get_FAKE_roundingmode()` in several helpers with `XXXROUNDINGFIXME`, so precise IEEE rounding behavior may be approximate.
- AES and PCMPxSTRx use dirty-helper kludges because VEX helpers cannot pass V128 values by value. Memory operands are copied into pseudo-register `XMM16`/`OFFB_YMM16`; correctness depends on helper-side interpretation and fx-state declarations.
- `dis_PCMPISTRI_3A` includes a FIXME about whether `regNoL == 16` is correct.
- `dis_PCMPxSTRx` supports only whitelisted immediate modes and returns failure for unverified modes.
- CPUID selection is intentionally approximate and tied to `archinfo->hwcaps`, with comments noting it should depend on VEX capabilities rather than the underlying CPU.
- TSX support is deliberately hacky: `xbegin` always aborts, `xabort` is effectively a no-op because no transaction is in progress, `xend` raises a fault, and `xtest` reports no transaction.
- IRET is described as extremely limited and ignores CS/SS.
- Some prefix handling is subtle: XACQUIRE/XRELEASE are allowed only for certain memory+LOCK forms; some cases delegate prefix validation to sub-decoders. This creates cross-function correctness dependencies.
- The line-range boundary truncates the CMPXCHG8B/16B implementation before its final diagnostics and return path, so the complete behavior of `0F C7 /1` must be reviewed in the next chunk.

## Unresolved Cross-Chunk References

- The chunk starts after the beginning of `dis_ESC_0F__SSE2`; earlier cases, initialization, and dispatch context are outside this range.
- The final CMPXCHG8B/16B case continues after line 22333. The report observes setup through flag update only, not the printed disassembly, final return, or fallback cases that follow.
- Later top-level dispatchers `dis_ESC_0F38`, `dis_ESC_0F3A`, and VEX/AVX decoders are declared after this chunk and are not covered here, though helpers in this chunk are clearly designed for both legacy and AVX paths.
- Many referenced helper functions and math routines are defined before this range or after it; their internal semantics are inferred only from names, arguments, comments, and call sites visible here.


### chunk_1bc63185d65f_0004 lines 22334-29165

# Chunk Research: chunk_1bc63185d65f_0004

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`, lines 22334-29165.

## Scope

This chunk covers the end of the legacy `0F` escape decoder, complete top-level decoders for `0F 38` and `0F 3A`, most of the VEX `0F` decoder, and the beginning of the VEX `0F 38` decoder. The requested range begins inside an existing `0F C7` case and ends inside `dis_ESC_0F38__VEX` while decoding opcode `0x3D`.

## APIs and Entry Points

- Tail of the enclosing legacy `0F` decoder: handles `RDRAND`/`RDSEED`, `BSWAP`, MMX dispatch, `{F}EMMS`, and fallback calls to SSE2/SSE3/SSE4 decoders before returning `deltaIN` on failure.
- `dis_ESC_0F38(dres, archinfo, vbi, pfx, sz, deltaIN)`: decodes non-VEX `0F 38` instructions directly for `MOVBE`, delegates SSSE3/SSE4, then restarts and handles `ADCX`/`ADOX`.
- `dis_ESC_0F3A(dres, archinfo, vbi, pfx, sz, deltaIN)`: delegates non-VEX `0F 3A` SSSE3 and SSE4 immediate-form decoding.
- VEX helper APIs for 128-bit and 256-bit operations:
  - `dis_VEX_NDS_128_AnySimdPfx_0F_WIG`, `_simple`, `_complex`.
  - `dis_VEX_NDS_256_AnySimdPfx_0F_WIG`, `_simple`, `_complex`.
  - `dis_AVX128_E_V_to_G`, `dis_AVX256_E_V_to_G`, plus scalar lane variants for low 32-bit and low 64-bit operations.
  - Shift helpers for scalar shift counts, vector shift counts, and immediate shifts: `dis_AVX128_shiftV_byE`, `dis_AVX256_shiftV_byE`, `dis_AVX_var_shiftV_byE`, `dis_AVX128_shiftE_to_V_imm`, `dis_AVX256_shiftE_to_V_imm`.
  - Comparison helpers `dis_AVX128_cmp_V_E_to_G` and `dis_AVX256_cmp_V_E_to_G`.
  - Unary helpers for AVX128/AVX256 all-lane operations.
- Conversion and vector math helpers: `dis_CVTDQ2PD_256`, `dis_CVTPD2PS_256`, `math_VPUNPCK_*_YMM`, `math_VPACK*_*_YMM`, `math_PERMIL*`, and `math_VPERMD`.
- `dis_ESC_0F__VEX(dres, uses_vvvv, archinfo, vbi, pfx, sz, deltaIN)`: large VEX `0F` opcode switch.
- `dis_SHIFTX`, `dis_FMA`, `dis_VMASKMOV`, and `dis_VGATHER`: helper decoders used by VEX `0F 38` logic.
- `dis_ESC_0F38__VEX(dres, uses_vvvv, archinfo, vbi, pfx, sz, deltaIN)`: begins VEX `0F 38` switch and is only partially contained in this chunk.

## Control Flow

- Legacy tail:
  - `RDRAND`/`RDSEED` require `0F C7 /6` or `/7`, register E operand, no `F2/F3`, valid operand size, and relevant `archinfo->hwcaps`. Success emits dirty helper calls and returns updated `delta`; otherwise falls through to failure.
  - `BSWAP` accepts opcodes `0xC8` through `0xCF` with no `F2/F3`, only size 4 or 8, and writes back to the REX.B-selected integer register.
  - MMX opcodes are attempted only when no SIMD prefix is present. The detailed implementation is delegated to `dis_MMX`.
  - `{F}EMMS` are handled as corner cases, then the decoder tries SSE2, SSE3, and SSE4 helper decoders in order. If none accepts, it returns `deltaIN`.
- `dis_ESC_0F38`:
  - Direct switch first handles `MOVBE` load/store opcodes `0xF0` and `0xF1` for memory-only E operands.
  - It then tries SSSE3 and SSE4 helper decoders.
  - It deliberately resets `delta` to `deltaIN` before trying later direct cases, so earlier failed delegate attempts do not leak partial byte consumption.
  - `ADCX` and `ADOX` share opcode `0xF6`, are gated on prefix (`66` or `F3`) and AVX hwcaps, and use `dis_op2_E_G` with carry or overflow flag variants.
- `dis_ESC_0F3A`:
  - Contains no local opcode handling in this range beyond an empty switch. It only tries `dis_ESC_0F3A__SupSSE3` and `dis_ESC_0F3A__SSE4`, then fails.
- VEX helpers:
  - Most helpers read ModRM, select destination from `gregOfRexRM`, source E from register or `disAMode`, source V from `getVexNvvvv`, emit IR, set `*uses_vvvv`, and return updated `delta`.
  - Generic binary helpers choose either a direct `IROp` or a provided math callback. Ops requiring rounding mode use `get_FAKE_roundingmode`.
  - Scalar-lane AVX helpers preserve upper XMM lanes from V where x86 semantics require it, then zero the upper YMM half.
  - Comparison helpers decode an immediate predicate through `findSSECmpOp`; invalid predicates return the original `delta` to signal failure.
- `dis_ESC_0F__VEX`:
  - Initializes `*uses_vvvv = False`, switches on the VEX `0F` opcode byte, and returns `deltaIN` unless a case jumps to `decode_success`.
  - Cases are grouped by opcode with prefix and VEX.L/REX.W checks. Successful cases either inline IR emission or delegate to the helpers above and then jump to `decode_success`.
  - Opcode coverage in this chunk includes VEX moves (`VMOVSD/SS`, `VMOVUPS/UPD`, `VMOVAPS/APD`, `VMOVDQA/DQU`, `VMOVD/Q`, `VMOVNT*`, `VLDDQU`), unpack/shuffle/insert/extract families, scalar and packed conversions, compares, arithmetic, logical ops, packed integer ops, shifts, horizontal add/sub, `VZEROUPPER`, `VZEROALL`, `VSTMXCSR`, and `VLDMXCSR`.
- `dis_ESC_0F38__VEX`:
  - Starts with SSSE3/AVX2-style vector helpers and a switch beginning at opcode `0x00`.
  - This chunk covers opcodes `0x00` through the start of `0x3D`, including shuffles, horizontal add/sub, sign/abs, permutes, tests, broadcasts, packed extend/narrow, mask moves, and min/max/compare operations.

## State and Effects

- Guest integer register state is read and written through helpers such as `getIReg*`, `putIReg*`, `getIRegE/G/V`, and `putIRegG/E`.
- XMM/YMM state is accessed through `getXMMReg`, `getYMMReg`, lane helpers, and `putYMMReg*` helpers. AVX128 instructions commonly zero the upper 128 bits via `putYMMRegLoAndZU` or `putYMMRegLane128(..., 1, mkV128(0))`.
- Memory state is read and written with little-endian `loadLE` and `storeLE`. Masked operations use guarded IR statements (`IRStmt_LoadG`, `IRStmt_StoreG`).
- Alignment-sensitive instructions call `gen_SIGNAL_if_not_16_aligned` or `gen_SIGNAL_if_not_32_aligned` before aligned loads/stores.
- `RDRAND`/`RDSEED` use `IRDirty` calls to `amd64g_dirtyhelper_RDRAND` or `amd64g_dirtyhelper_RDSEED`; they write the destination register and update the condition-code pseudo-state with `AMD64G_CC_OP_COPY`, carry as success, and other flags cleared.
- `ADCX`/`ADOX` update arithmetic state through `dis_op2_E_G` using carry or overflow flag-specific modes.
- `VSTMXCSR`/`VLDMXCSR` delegate MXCSR state handling.
- `VZEROUPPER` clears high 128-bit lanes of all 16 YMM registers. `VZEROALL` clears all visible YMM register contents.
- `dis_VGATHER` has nontrivial state updates: it updates the mask register to sign-bit masks, conditionally loads selected lanes, clears gathered mask lanes, may zero upper lanes, and avoids invalid AVSIB register combinations by failing early.

## Dependencies

- Decoder byte and prefix machinery: `getUChar`, `Prefix`, `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveNo66noF2noF3`, `haveF2orF3`, `haveVEX`, `getVexL`, `getVexNvvvv`, `getRexW`, and REX-aware register selectors.
- Address decoding: `disAMode`, `disAVSIBMode`, `handleAddrOverrides`, and `VexAbiInfo`.
- Hardware capability checks: `VexArchInfo` and `VEX_HWCAPS_AMD64_RDRAND`, `VEX_HWCAPS_AMD64_RDSEED`, `VEX_HWCAPS_AMD64_AVX`.
- IR construction APIs: `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU*`, `mkV128`, `unop`, `binop`, `triop`, `IRExpr_ITE`, `IRExpr_Qop`, `IRStmt_Dirty`, `IRStmt_LoadG`, `IRStmt_StoreG`, `loadLE`, `storeLE`.
- VEX IR operations: vector integer, vector floating, conversion, compare, pack, unpack, permutation, shift, min/max, average, multiply-add, and rounding-mode operations.
- Shared math and decoder helpers defined outside or in earlier chunks: `math_BSWAP`, `dis_MMX`, `do_EMMS_preamble`, SSE/SSSE3/SSE4 decoders, `findSSECmpOp`, `requiresRMode`, conversion helpers, shuffle helpers, horizontal arithmetic helpers, `math_PSRLDQ`, `math_PSLLDQ`, `math_PMULUDQ_*`, `math_PMADDWD_*`, `math_PSADBW_*`, `dis_STMXCSR`, `dis_LDMXCSR`, and many `dis_*` conversion/move helpers.
- Diagnostic output uses `DIP` and register/memory name helpers such as `nameXMMReg`, `nameYMMReg`, `nameIReg*`, and `dis_buf`.

## Risks and Edge Cases

- Several comments explicitly note missing or approximate feature gating: non-VEX SSSE3/SSE4 decoders are tried without consulting guest hwcaps, and `ADCX`/`ADOX` are only roughly gated on AVX.
- Rounding uses `get_FAKE_roundingmode` in generic helpers and FMA, with comments marking rounding as unresolved. Some conversion paths use `get_sse_roundingmode`.
- The chunk contains TODO/FIXME comments for alignment checks on scalar `VMOVSD/SS` memory forms and for commoning 128/256 helper implementations.
- Some instruction documentation is questioned in comments, especially `VMOVQ` forms around opcode `0x7E` and REX.W ambiguity.
- Scalar AVX instructions require careful lane preservation and upper-YMM zeroing; mistakes here would produce subtle architectural state bugs.
- `dis_AVX_var_shiftV_byE` uses per-lane decomposition and manual zero/sign-fill semantics for out-of-range shift counts; it is sensitive to size and signedness.
- Gather emulation uses conditional loads with `RSP` as a safe fallback address expression when the mask lane is false. This avoids unwanted faults but is subtle and depends on IR conditional semantics.
- `dis_FMA` builds operand order from opcode bits and then rearranges operand arrays. Incorrect order or negation handling would affect many FMA3 opcodes.
- Decode-failure convention is mixed: most large switch cases return `deltaIN` through a common failure path, while some helpers return their input `delta` on invalid subforms. Callers compare deltas to distinguish success.

## Unresolved Cross-Chunk References

- The requested range starts in the middle of a larger legacy `0F` decoder. The setup for the surrounding switch, local variables, and the earlier part of opcode `0xC7` are in a previous chunk.
- `dis_ESC_0F38__VEX` continues past line 29165. Opcode `0x3D` is incomplete in this chunk: the 256-bit `VPMAXSD` case has selected `Iop_Max32Sx8` but the success jump and following cases are in the next chunk.
- Many helpers called here are defined outside this chunk, including most SSE/SSSE3/SSE4 decoders, conversion helpers, shuffle/math helpers, MMX decoding, MXCSR helpers, and dirty helper implementations.
- The top-level dispatcher that chooses between non-VEX `0F`, `0F38`, `0F3A`, VEX `0F`, and VEX `0F38` is outside this range.


### chunk_f20e75c64226_0005 lines 29166-32703

# Chunk Research: chunk_f20e75c64226_0005

Source: `sources/valgrind/VEX/priv/guest_amd64_toIR.c`
Line range: 29166-32703

## Scope Note

This chunk starts in the middle of `dis_ESC_0F38__VEX`, at the tail of the `VPMAXSD` 256-bit case, continues through the rest of the VEX `0F38` decoder, defines helper routines used by FMA4/XOP-style VEX decoding, implements the VEX `0F3A` decoder, and then contains the main AMD64 single-instruction dispatcher tail plus the exported `disInstr_AMD64` entry point. It ends with a commented-out alternative `gen_LZCNT` implementation.

## APIs and Entry Points

- `dis_ESC_0F38__VEX(...)` tail, visible from line 29166 through its return at line 30282:
  - Decodes VEX-encoded `0F 38` opcodes.
  - Returns advanced `delta` on success and original `deltaIN` on failure.
  - Mutates `*uses_vvvv` for instructions that consume the VEX source field.
  - Mutates `dres->hint` for verbose FMA decodes.

- `decode_vregW(Int count, Long delta, UChar modrm, Prefix pfx, const VexAbiInfo* vbi, IRTemp *v, UInt *dst, Int swap)` at lines 30288-30333:
  - Helper for FMA4-style operand decoding.
  - Populates up to four `V128` temps in destination/source order.
  - Resolves ModRM register or memory source, VEX `vvvv`, and an extra encoded source nibble for four-operand forms.
  - Returns the updated byte offset after consuming ModRM and, indirectly, immediate-like source encoding.

- `dis_FMA4(Prefix pfx, Long delta, UChar opc, Bool* uses_vvvv, const VexAbiInfo* vbi)` at lines 30335-30413:
  - Decodes a subset of AMD FMA4 opcodes from the `0F3A` map ranges handled later by `dis_ESC_0F3A__VEX`.
  - Uses `decode_vregW` for four-operand XMM-only forms.
  - Emits scalar or packed multiply-add IR through `Iop_MAddF32`/`Iop_MAddF64`.
  - Always marks `*uses_vvvv = True`.

- `math_VPERMILPS_128(IRTemp sV, UInt imm8)` at lines 30421-30436:
  - Local vector permutation helper for immediate-controlled 128-bit `VPERMILPS`.
  - Splits one `V128` into four 32-bit lanes and reconstructs a permuted `V128`.

- `dis_VCVTPS2PH(const VexAbiInfo* vbi, Prefix pfx, Long delta, Bool is256bit)` at lines 30439-30480:
  - Handles F16C `VCVTPS2PH` for 128-bit and 256-bit sources.
  - Converts packed FP32 to packed FP16 using `Iop_F32toF16x4` or `Iop_F32toF16x8`.
  - Writes either an XMM register destination or memory destination.

- `dis_ESC_0F3A__VEX(...)` at lines 30484-32090:
  - Decodes VEX-encoded `0F 3A` immediate opcodes.
  - Returns advanced `delta` on success and original `deltaIN` on failure.
  - Mutates `*uses_vvvv` for NDS/NDD instructions that consume VEX `vvvv`.
  - Uses `archinfo` for F16C feature gating.

- `disInstr_AMD64_WRK(...)` at lines 32103-32524:
  - Main worker for decoding one AMD64 instruction into IR.
  - Handles special Valgrind pseudo-instruction sequences before normal prefix/opcode decoding.
  - Parses legacy, REX, and VEX prefixes, validates illegal combinations, routes to the relevant escape decoder, and finalizes decode success or failure.

- `disInstr_AMD64(...)` at lines 32537-32631:
  - Exported top-level AMD64 instruction decoder.
  - Sets file-scope globals for the current IRSB/code/IP/endness.
  - Calls `disInstr_AMD64_WRK`.
  - Performs post-decode consistency checks for next-RIP assumptions and LOCK/CAS handling.

- Commented-out `gen_LZCNT` alternative at lines 32638-32698:
  - Not compiled. Documents a possible Memcheck-friendlier leading-zero-count implementation using bit propagation and population count.

## VEX `0F38` Decoder Tail

The visible `0F38` tail is a large opcode switch where each successful case emits IR and jumps to the local `decode_success` label, while misses fall through to return `deltaIN`.

- Arithmetic/vector min-max and multiply:
  - `VPMAXUW`, `VPMAXUD`, and `VPMULLD` are decoded for 128-bit and 256-bit AVX forms using generic `dis_VEX_NDS_*_simple` helpers and the relevant vector IROps (`Iop_Max16Ux8`, `Iop_Max16Ux16`, `Iop_Max32Ux4`, `Iop_Max32Ux8`, `Iop_Mul32x4`, `Iop_Mul32x8`).
  - The chunk begins at the `VPMAXSD` success path from the preceding case; the full case body is mostly outside the range.

- Specialized AVX/SSE integer helpers:
  - `VPHMINPOSUW` delegates to `dis_PHMINPOSUW_128(..., True/*isAvx*/)` for only the 128-bit 66-prefixed form.
  - Variable shifts `VPSRLVD/VPSRLVQ`, `VPSRAVD`, and `VPSLLVD/VPSLLVQ` delegate to `dis_AVX_var_shiftV_byE`, keyed by W bit and vector length. These explicitly set `*uses_vvvv = True`.

- Broadcast instructions:
  - `VPBROADCASTD/Q/B/W` are implemented inline for 128-bit and 256-bit outputs.
  - Register sources read only the low XMM lane (`getXMMRegLane32`, `getXMMRegLane64`, or low byte/word of lane 0); memory sources use `disAMode` then `loadLE`.
  - 128-bit forms write through `putYMMRegLoAndZU`, while 256-bit forms write through `putYMMReg`.
  - `VBROADCASTI128` supports only the 256-bit memory form and rejects register ModRM sources.

- Masked moves and gathers:
  - `VPMASKMOVD/Q` load and store forms delegate to `dis_VMASKMOV`, with element width selected by W bit and output width selected by VEX.L.
  - `VPGATHERDD/DQ/QD/QQ` and floating gathers `VGATHERDPS/DPD/QPS/QPD` delegate to `dis_VGATHER`.
  - Gather callers preserve `delta0` and only accept success if `dis_VGATHER` advances `delta`; this lets the helper reject illegal addressing/mask combinations without making the whole switch falsely succeed.
  - Gather forms require memory addressing (`!epartIsReg(getUChar(delta))`) and mark VEX source usage through the helper.

- FMA3:
  - Opcode ranges `0x96..0x9F`, `0xA6..0xAF`, and `0xB6..0xBF` are dispatched to `dis_FMA`.
  - Prefix requirement is 66-only, with opcode bits selecting 132/213/231 order, add/sub/negative variants, scalar/packed, and float/double.
  - Success sets `*uses_vvvv = True` and `dres->hint = Dis_HintVerbose`.

- AES:
  - `VAESIMC`, `VAESENC`, `VAESENCLAST`, `VAESDEC`, and `VAESDECLAST` decode only 128-bit 66-prefixed forms via `dis_AESx`.
  - `VAESIMC` does not consume VEX `vvvv`; the other AES rounds set `*uses_vvvv = True`.

- BMI/BMI2 integer instructions in VEX encoding:
  - `ANDN`, `BLSI`, `BLSMSK`, `BLSR`, `BZHI`, `PDEP`, `PEXT`, `MULX`, `SARX`, `SHLX`, `SHRX`, `BEXTR`, and `RORX`-adjacent dependencies are represented in this area.
  - These use GPR register helpers (`getIRegE/G/V`, `putIRegG/V`, `getIRegRDX`) and `szToITy`, `mkSizedOp`, `widenUto64`, `narrowTo`.
  - `PDEP` and `PEXT` call helper C functions `amd64g_calculate_pdep` and `amd64g_calculate_pext`.
  - Most BMI/BMI2 cases require no legacy mandatory prefix unless specified, VEX.L zero, and no legacy REX prefix. The W bit chooses 32-bit versus 64-bit operand size.
  - Flag behavior differs by instruction: `ANDN`, `BLS*`, `BZHI`, and `BEXTR` explicitly write condition-code dependency fields; `PDEP`, `PEXT`, `MULX`, and `RORX` preserve flags.

## FMA4/XOP Helper Flow

`decode_vregW` is tightly coupled to the VEX byte layout. It uses the current `delta`, the already-read `modrm`, and `getUChar(delta - 3)` to infer whether memory addressing must reserve an extra byte after the address. That dependence is subtle: callers must pass `delta` at the ModRM byte position and only in the encoding contexts expected by FMA4.

`dis_FMA4` derives operation shape from the opcode:

- `is_F32` comes from low opcode bit.
- `neg`, `alt`, and `sub` are derived from high opcode bits.
- Scalar variants are detected through `zero_64F` and `zero_96F`, causing upper lanes to be zeroed after lane computation.
- It computes two double lanes or four float lanes in a loop, using fake rounding mode and `Iop_MAddF32/F64`.
- It writes lane results with `putXMMRegLane32F` or `putXMMRegLane64F`, then zeroes the upper YMM half with `putYMMRegLane128(dst, 1, mkV128(0))`.

## VEX `0F3A` Decoder

`dis_ESC_0F3A__VEX` decodes immediate-bearing vector instructions. Common flow is:

1. Read opcode at `delta`, then advance `delta`.
2. Initialize `*uses_vvvv = False`.
3. Switch on opcode.
4. Validate mandatory prefixes, VEX.L, W, and hwcaps.
5. Read ModRM, register numbers, and immediate byte.
6. Use `disAMode(..., extra_bytes=1)` for memory forms where the immediate follows the addressing bytes.
7. Emit IR with vector lane helpers, scalar helpers, or shared sub-decoders.
8. Mark `*uses_vvvv` for instructions that consume VEX `vvvv`.
9. Return advanced `delta`; otherwise return `deltaIN`.

Major decoded groups:

- Permutes:
  - `VPERMQ/VPERMPD` permute 64-bit lanes in a 256-bit source.
  - `VPERMILPS/VPERMILPD` implement immediate lane permutation for 128-bit and 256-bit forms.
  - `VPERM2F128` and `VPERM2I128` combine 128-bit lanes from two YMM sources with immediate-selected zeroing.

- Blends:
  - `VPBLENDD`, `VBLENDPS`, `VBLENDPD`, `VPBLENDW`, and variable blends `VBLENDVPS/VBLENDVPD/VPBLENDVB`.
  - Immediate blends use `math_BLEND*` or `math_PBLENDW_128`; variable blends delegate to `dis_VBLENDV_128/256`.

- Rounding:
  - `VROUNDPS`, `VROUNDPD`, `VROUNDSS`, and `VROUNDSD`.
  - Immediate values with bits outside low nibble are rejected by breaking out of the case.
  - Rounding mode comes from immediate low bits or `get_sse_roundingmode()` when bit 2 is set.
  - 128-bit packed and scalar forms zero the upper YMM half.

- Extraction/insertion:
  - `VPEXTRB/W/D/Q`, `VEXTRACTPS`, `VINSERTF128`, `VEXTRACTF128`, `VPINSRB/D/Q`, `VINSERTPS`, `VINSERTI128`, `VEXTRACTI128`.
  - Extract-to-register forms often write the low XMM portion and zero the upper YMM half.
  - Extract-to-memory forms store the selected lane through `storeLE`.
  - `VEXTRACTF128` and `VEXTRACTI128` do not consume VEX `vvvv`, so they intentionally leave `*uses_vvvv` false.

- F16C:
  - `VCVTPS2PH` is gated by `archinfo->hwcaps & VEX_HWCAPS_AMD64_F16C`.
  - The helper writes half-width results to XMM or memory and does not use VEX `vvvv`.

- Dot-product and SAD/string/AES helpers:
  - `VDPPS` and `VDPPD` use `math_DPPS_128`/`math_DPPD_128`, with 256-bit `VDPPS` computed per 128-bit lane.
  - `VMPSADBW` uses `math_MPSADBW_128`, also per 128-bit half for YMM.
  - `VPCLMULQDQ` uses `math_PCLMULQDQ`.
  - `VPCMPxSTRx` opcodes delegate to `dis_PCMPxSTRx` and accept only helper success (`delta > delta0`), explicitly documenting that only selected glibc-observed cases are implemented.
  - `VAESKEYGENASSIST` delegates to `dis_AESKEYGENASSIST`.

- FMA4 and BMI:
  - `0x5C..0x5F`, `0x68..0x6F`, and `0x78..0x7F` are routed to `dis_FMA4` for 128-bit 66-prefixed forms only, with a FIXME noting the decoded instruction list is not enumerated.
  - `RORX` is implemented for F2-prefixed, VEX.L=0, no-legacy-REX forms, with W selecting 32/64-bit GPR size and flags preserved.

## Main Decode Worker Control Flow

`disInstr_AMD64_WRK` initializes local decode state (`delta`, `delta_start`, `sz`, `pfx`, `esc`, `dres`, `expect_CAS`) and then follows these phases:

- Special pseudo-instructions:
  - Detects a 16-byte rotate preamble followed by a sentinel `xchgq`.
  - `xchgq %rbx,%rbx`: emits an `Ijk_ClientReq` jump to model a client request.
  - `xchgq %rcx,%rcx`: moves `guest_NRADDR` into `%rax`.
  - `xchgq %rdx,%rdx`: emits a no-redirection call through `%rax`, manually pushes return address, and jumps with `Ijk_NoRedir`.
  - `xchgq %rdi,%rdi`: injects IR through `vex_inject_ir`, records current-message start/length, advances RIP, and stops with `Ijk_InvalICache`.
  - Unknown sentinel after the preamble is a decode failure.

- Prefix parsing:
  - Accepts up to seven legacy prefixes.
  - Summarizes 66, ASO, F2, F3, LOCK, segment overrides, and REX bits into `pfx`.
  - LOCK immediately sets `*expect_CAS = True`; later rejection clears it.

- VEX parsing:
  - Only active when `archinfo->hwcaps & VEX_HWCAPS_AMD64_AVX`.
  - Parses 3-byte VEX `C4` and 2-byte VEX `C5`.
  - Converts inverted VEX R/X/B and vvvv bits into `pfx` fields.
  - Maps VEX `m-mmmm` to `ESC_0F`, `ESC_0F38`, or `ESC_0F3A`; invalid maps fail.
  - Maps VEX `pp` to existing prefix bits.
  - Rejects simultaneous VEX and legacy REX prefix.

- Validation:
  - Rejects both F2 and F3 at once.
  - Rejects multiple segment overrides.
  - Rejects FS/GS overrides unless `vbi` says those segment bases are assumed constant.
  - Computes nominal operand size as 4, overridden to 2 by 66 and to 8 by REX.W.
  - Validates LOCK prefixes through `can_be_used_with_LOCK_prefix(&guest_code[delta])`.

- Escape dispatch:
  - Non-VEX instruction streams consume legacy opcode escapes `0F`, `0F 38`, or `0F 3A`, then dispatch to `dis_ESC_NONE`, `dis_ESC_0F`, `dis_ESC_0F38`, or `dis_ESC_0F3A`.
  - VEX streams dispatch by the already parsed escape to `dis_ESC_0F__VEX`, `dis_ESC_0F38__VEX`, or `dis_ESC_0F3A__VEX`.
  - If a VEX instruction handler does not mark `uses_vvvv`, the worker requires `getVexNvvvv(pfx) == 0`; otherwise the instruction is rejected as invalid encoding.
  - Decode success requires the selected handler to advance beyond `delta_at_primary_opcode`.

- Failure and success labels:
  - Failure optionally prints diagnostic bytes and prefix state, restores guest RIP to the current instruction, emits an `Ijk_NoDecode` jump, sets `dres.len = 0`, clears `*expect_CAS`, and returns.
  - Success writes next RIP when `dres.whatNext == Dis_Continue`; stop-here decodes are assumed to have already emitted their control transfer state.
  - Success sets `dres.len = delta - delta_start` and returns.

## Top-Level `disInstr_AMD64` State and Checks

`disInstr_AMD64` is the externally visible adapter from VEX to this file's global-state-heavy decoder. It sets:

- `guest_code`
- `irsb`
- `host_endness`
- `guest_RIP_curr_instr`
- `guest_RIP_bbstart`
- `guest_RIP_next_assumed`
- `guest_RIP_next_mustcheck`

It records the starting and ending IR statement indices around `disInstr_AMD64_WRK`. Two important consistency checks follow:

- If a helper predicted next RIP (`guest_RIP_next_mustcheck`) and the computed `guest_RIP_curr_instr + dres.len` differs, it prints diagnostics, re-disassembles with frontend tracing enabled, and panics.
- If LOCK prefix handling predicted a CAS (`expect_CAS`) but the emitted statement range does not contain an `Ist_CAS`, or vice versa, it re-disassembles with tracing, prints emitted statements, and panics.

## State Mutations

- Vector register state:
  - XMM/YMM writes use `putYMMReg`, `putYMMRegLoAndZU`, `putYMMRegLane*`, `putXMMRegLane*`.
  - 128-bit VEX forms usually zero the upper YMM half.

- Integer register state:
  - BMI/BMI2 and special pseudo-instructions use `putIReg*` helpers.
  - `call-noredir` explicitly decrements `%rsp` and stores the synthetic return address.

- Memory state:
  - Memory operands are loaded through `loadLE`.
  - Extract, convert-to-half, call stack, and masked move paths write through `storeLE` or helper routines.

- Flags:
  - BMI/BMI1-style instructions that define flags write `OFFB_CC_OP`, `OFFB_CC_DEP1`, `OFFB_CC_DEP2`, and `OFFB_CC_NDEP`.
  - Several BMI2 instructions explicitly preserve flags by not writing condition-code state.

- Decode metadata:
  - `delta` is the byte cursor and primary success signal.
  - `uses_vvvv` controls final VEX encoding validation.
  - `expect_CAS` links LOCK parsing to post-decode IR validation.
  - `dres.whatNext`, `dres.jk_StopHere`, `dres.hint`, and `dres.len` describe dispatcher control flow.

## Dependencies

- Prefix and operand helpers from earlier chunks:
  - `have66noF2noF3`, `haveF2no66noF3`, `haveF3no66noF2`, `haveNo66noF2noF3`, `haveREX`, `haveLOCK`, `getRexW`, `getRexR`, `getRexX`, `getRexB`, `getVexL`, `getVexNvvvv`.
  - `gregOfRexRM`, `eregOfRexRM`, `gregLO3ofRM`, `epartIsReg`, `disAMode`, `getUChar`.

- IR construction helpers:
  - `newTemp`, `assign`, `stmt`, `mkexpr`, `mkU8`, `mkU32`, `mkU64`, `mkU`, `mkV128`, `loadLE`, `storeLE`, `binop`, `unop`, `triop`, `IRExpr_Qop`, `IRExpr_ITE`, `mkIRExprCCall`.

- Register helpers:
  - GPR helpers such as `getIRegE`, `getIRegG`, `getIRegV`, `getIRegRDX`, `putIRegG`, `putIRegV`, `putIRegRAX`, `putIReg64`.
  - XMM/YMM helpers such as `getXMMReg`, `getYMMReg`, lane extractors, and lane writers.

- Vector math helpers defined outside this chunk:
  - `breakupV128to32s`, `breakupV128to64s`, `breakupV256to32s`, `breakupV256to64s`, `breakupV256toV128s`, `mkV128from32s`, `math_BLEND*`, `math_PBLENDW_128`, `math_PALIGNR_XMM`, `math_DPPS_128`, `math_DPPD_128`, `math_MPSADBW_128`, `math_PCLMULQDQ`, `math_INSERTPS`, `math_PINSR*`, and many `dis_*` sub-decoders.

- Helper C calls:
  - `amd64g_calculate_pdep`
  - `amd64g_calculate_pext`
  - Other dirty helpers and IR injection hooks are referenced indirectly or directly through `vex_inject_ir`.

- Architecture metadata:
  - `archinfo->hwcaps` gates AVX VEX parsing and F16C instruction availability.
  - `vbi->guest_amd64_assume_fs_is_const` and `vbi->guest_amd64_assume_gs_is_const` gate segment override acceptance.

## Risks and Edge Cases

- The chunk starts mid-case, so the full `VPMAXSD` context depends on the previous chunk.
- `delta` advancement is the central correctness signal. Any helper that advances incorrectly can cause either false decode success, wrong instruction length, or incorrect RIP update.
- Many immediate-bearing memory forms rely on `disAMode(..., extra_bytes=1)` so address decoding does not consume the following immediate. This is easy to break when adding new cases.
- `uses_vvvv` must be correct. If an instruction consumes VEX `vvvv` but fails to set it, valid encodings can be rejected. If it is set for an instruction that does not use `vvvv`, invalid encodings can be accepted.
- 128-bit VEX forms must generally zero upper YMM bits. Some cases do this manually with lane writes, and omissions could preserve stale upper state.
- Gather decoding is intentionally conservative: helper non-advance means failure. Future edits must preserve the `delta0` check to avoid accepting helper-rejected gathers.
- `decode_vregW` depends on `getUChar(delta - 3)` and on caller byte-position conventions. This is fragile and should be treated as tightly bound to the FMA4 call path.
- `dis_FMA4` has a FIXME in the parent decoder that the instruction list is not enumerated. The opcode ranges are broad, so support boundaries are not obvious from local comments.
- `VCVTPS2PH` register destinations always write through `putYMMRegLoAndZU` even for half-width results; correctness depends on the helper's packing and zero-extension assumptions.
- LOCK handling spans prefix parsing, opcode validation, individual instruction lowering, and top-level CAS verification. A new locked instruction implementation must update both decode allowance and emitted `Ist_CAS` behavior consistently.
- Segment overrides are rejected unless the ABI info says FS/GS bases are constant. This means instruction support is context-sensitive and can fail for otherwise valid machine code.
- Special pseudo-instruction detection reads 19 bytes from `guest_code + delta` without local bounds checks; the surrounding VEX translation infrastructure must guarantee enough accessible bytes.

## Unresolved Cross-Chunk References

- Earlier definitions of prefix flags, VEX bit interpretation, register naming, and register read/write helpers are required to fully verify operand selection.
- Most shared SIMD math helpers and sub-decoders (`dis_VGATHER`, `dis_VMASKMOV`, `dis_FMA`, `dis_AESx`, `dis_PCMPxSTRx`, extraction/insertion helpers, blend helpers) are outside this line range.
- The full `dis_ESC_0F38__VEX` function prologue and earlier cases are outside this chunk, including local variable initialization and earlier opcode handling.
- The non-VEX decoders (`dis_ESC_NONE`, `dis_ESC_0F`, `dis_ESC_0F38`, `dis_ESC_0F3A`) and VEX `0F` decoder are only called here, not defined here.
- The top-of-file description of special pseudo-instruction sequences is referenced but not in this chunk.
- `can_be_used_with_LOCK_prefix` is called here but implemented earlier.
- The semantics of `guest_RIP_next_assumed` and where helpers set it are only validated here; producers are elsewhere.
- Dirty/helper functions such as `amd64g_calculate_pdep`, `amd64g_calculate_pext`, and `vex_inject_ir` are external to this chunk.


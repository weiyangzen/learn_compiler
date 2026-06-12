# Research: sources/valgrind/VEX/priv/host_s390_defs.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b30d82f8a6af_0001: lines 1-9746
- chunk_8fbd753bd516_0002: lines 9747-10614

## Synthesized Findings

### chunk_b30d82f8a6af_0001 lines 1-9746

# Chunk Research: chunk_b30d82f8a6af_0001

Source path: `sources/valgrind/VEX/priv/host_s390_defs.c`
Line range: 1-9746

## Scope

This chunk covers almost all of the s390x VEX host instruction-definition implementation up to the middle of `s390_insn_xdirect_emit`. It includes register and address-mode constructors, register-allocation integration, instruction constructors, debug string formatting, low-level z/Architecture byte emitters, high-level emitters for scalar integer, floating-point, decimal-floating-point, memory, atomic, helper-call, FPC, and the beginning of translation-chaining direct-exit emission.

The requested range does not include the final emitter dispatcher (`emit_S390Instr`), vector-instruction high-level emitters after line 9746, event-check/profile-counter emitters after line 9746, or the actual translation-chain patch/unpatch public routines. Those are visible only as forward declarations, comments, or direct dependencies in this chunk.

## APIs And Data Defined

- Register constructors and printers: `s390_hreg_gpr`, `s390_hreg_fpr`, `s390_hreg_vr`, `s390_hreg_as_string`, `s390_hreg_guest_state_pointer`, and `s390_hreg_stack_pointer`. These wrap VEX `HReg` values for s390 GPR, FPR, and vector register classes and rely on `gpr_index[16]` and `vr_index[32]` initialized by the register universe.
- Address-mode constructors and helpers: `s390_amode_b12`, `s390_amode_b20`, `s390_amode_bx12`, `s390_amode_bx20`, `s390_amode_for_guest_state`, `s390_amode_for_stack_pointer`, `s390_amode_as_string`, `s390_amode_is_sane`, `ppS390AMode`, `fits_signed_20bit`, `fits_unsigned_12bit`, `s390_amode_get_reg_usage`, and `s390_amode_map_regs`. Address modes use `S390_AMODE_B12/B20/BX12/BX20` and encode base, optional index, and displacement constraints.
- Register-allocation API: `getRRegUniverse_S390`, `getRegUsage_S390Instr`, `mapRegs_S390Instr`, `genSpill_S390`, `genReload_S390`, `directReload_S390`, `genMove_S390`, and `ppHRegS390`. The universe makes GPRs 1-11, FPRs 0-15, and VRs 16-31 allocatable while reserving r0, r12, r13, r14, and r15.
- Instruction constructors: `s390_insn_*` functions allocate and populate `s390_insn` variants for load/store/move/memcpy, conditional move, immediate load, ALU/ALU3, multiply/divide, CLZ, unary ops, tests, cc-to-bool, compare-and-swap, helper calls, BFP/DFP/fp conversions, memory immediate/add, memory fence, FPC rounding-mode setup, exits (`xdirect`, `xindir`, `xassisted`), event checks, profile increment, and vector wrapper instructions.
- Debug printing API: `s390_guest_regname`, `s390_cc_as_string`, `s390_jump_kind_as_string`, `s390_sprintf`, `s390_insn_as_string`, `ppS390Instr`. These produce Valgrind virtual-instruction text and symbolic guest-state names for guest/shadow/spill offsets.
- Low-level encoding helpers: `emit`, `emit_2bytes`, `emit_4bytes`, `emit_6bytes`, many `emit_*` format builders (`RI`, `RIL`, `RR`, `RRE`, `RS`, `RXY`, vector formats, etc.), and hundreds of `s390_emit_<mnemonic>` wrappers for concrete z/Architecture instructions.
- High-level code emitters in range: `s390_insn_load_emit`, `store_emit`, `move_emit`, `memcpy_emit`, `load_immediate_emit`, `alu_emit`, `alu3_emit`, `widen_emit`, `negate_emit`, `popcnt_emit`, `vec_duplicate_emit`, `unop_emit`, `test_emit`, `cc2bool_emit`, `cas_emit`, `cdas_emit`, `compare_emit`, `mul_emit`, `div_emit`, `divs_emit`, `clz_emit`, `helper_call_emit`, `cond_move_emit`, BFP/DFP/fp emitters, `mfence_emit`, `mimm_emit`, `madd_emit`, `set_fpc_bfprm_emit`, `set_fpc_dfprm_emit`, and translation-chain helpers through the first patchable load in `s390_insn_xdirect_emit`.

## Control Flow

Most runtime control flow is tag dispatch over `s390_insn->tag`, operand tag, register class, instruction size, and address-mode kind.

Register allocation flow starts in `getRRegUniverse_S390`: it lazily initializes real registers, stores register-index mappings, and then allocator callbacks call `s390_insn_get_reg_usage` and `s390_insn_map_regs`. Those two large switches must remain aligned with every `S390_INSN_*` variant because incorrect read/write/modify classification directly affects allocation and spilling.

Spill/reload flow uses guest-state address modes and emits ordinary load/store virtual instructions. `directReload_S390` recognizes selected instruction shapes that read a spilled vreg once and rewrites them to use the spill slot directly, with special displacement adjustments for right-aligned GPR spill slots, extension widths, vector element extraction, and vector replication.

Constructor flow is mostly allocation plus invariant checks. Some constructors allocate detail structs (`s390_cdas`, `s390_helper_call`, `s390_dfp_binop`, `s390_fp_convert`) to keep larger variant data off the main union. FP128 and DFP128 constructors validate the special s390 register-pair layout with `is_valid_fp128_regpair`.

Emit flow is layered: high-level emitters choose an instruction sequence, concrete `s390_emit_*` wrappers choose a format encoder, format encoders pack fields into a `ULong`, and `emit` copies the big-endian instruction bytes into the output buffer. If `VEX_TRACE_ASM` is set, `emit` calls `s390_disasm` before copying.

Conditional flows do local branch backpatching. `s390_insn_helper_call_emit` reserves BRC slots before and after the call when the helper is conditional and has a non-void return. `s390_insn_cond_move_emit` prefers conditional-load instructions for integer moves when possible, then falls back to a branch-over-move sequence. The visible part of `s390_insn_xdirect_emit` similarly reserves a conditional BRC before updating guest IA and starting the chain-me sequence.

## State And Data Effects

- Static process state: `gpr_index` and `vr_index` are initialized once by `getRRegUniverse_S390`; string printers return static buffers that are overwritten on later calls.
- Allocation state: instruction and detail objects are allocated from `LibVEX_Alloc_inline`; this chunk does not free them.
- Register allocator metadata: `s390_insn_get_reg_usage` populates `HRegUsage` including move hints, call clobbers, and read/write/modify effects. Helper calls conservatively mark volatile GPRs r1-r5, FPRs f0-f7, and VRs v16-v31 as written, and mark ABI argument registers as read.
- Generated host code buffer: emitters mutate the caller-provided `UChar *buf` by writing z/Architecture machine instructions and returning the advanced pointer. Many emitters use fixed scratch registers, especially r0, r1, and `S390_REGNO_TCHAIN_SCRATCH`.
- Guest state and memory effects represented by emitted code: load/store/memcpy/mimm/madd affect guest-state or memory address modes; compare/test/FP compare affect or read condition codes; FPC setters load guest FPC, mask/merge rounding-mode bits, and emit `SFPC`; xdirect begins updating guest IA before dispatch chaining.
- Host feature-dependent behavior: `s390_insn_cc2bool_emit` and immediate conditional moves use load-on-condition variants when `s390_host_has_lsc2` is available.

## Dependencies

- Local headers define the contracts used here: `host_s390_defs.h` provides `s390_insn`, tags, enums, and public prototypes; `libvex_s390x_common.h` and `s390_defs.h` provide condition codes, register numbers, host feature flags, displacement helpers, and instruction constants; `guest_s390_defs.h` provides `S390X_GUEST_OFFSET`.
- Generic VEX infrastructure supplies `HReg`, `RRegUniverse`, `HRegUsage`, `HRegRemap`, `RetLoc`, `IRJumpKind`, `LibVEX_Alloc_inline`, `vassert`, `vpanic`, tracing flags, and string utilities.
- `s390_disasm` is used only for trace printing of emitted bytes.
- The code depends on ABI facts: helper arguments in r2+, return in the configured `RetLoc`, volatile registers r0-r5/f0-f7, link register r14, stack pointer r15, guest-state pointer r13, and translation-chain scratch r12.
- The low-level encoder assumes s390 big-endian instruction byte layout by constructing fields in integer values and copying from high-order bytes of a host `ULong`.
- Floating-point and decimal-floating-point emitters depend on instruction-set support represented by the available `s390_emit_*` opcodes; PFPO conversion uses constants such as `S390_PFPO_F32_TO_D32`.

## Risks And Invariants

- `gpr_index` and `vr_index` must be initialized before real-register constructors are used for every register number. The constructors assert the index is valid.
- Address-mode displacement invariants are strict: B12/BX12 require unsigned 12-bit offsets; B20/BX20 require signed 20-bit offsets; indexed modes require nonzero base and index registers at construction time. Some high-level instructions further require B12 only, because MVC/MVI/MVHI/translation-exit layouts do not support all amodes.
- Register zero is special on s390 and is treated as "no base/index" in address modes. Incorrectly remapping or using r0 as an address base would change addressing semantics.
- Register usage and remap switches must cover all instruction tags. Missing or misclassified uses can cause allocator corruption, bad spills, or clobbered live values.
- Several emitters use scratch registers that are outside normal allocation assumptions. Examples include r0 for immediate/load scratch, r1 for helper-call target and translation-chain BASR protocol, and r0/r1 as the compare-double-and-swap pair.
- 128-bit FP/DFP register pairs are constrained to `(0,2)`, `(1,3)`, `(4,6)`, `(5,7)`, `(8,10)`, `(9,11)`, `(12,14)`, `(13,15)`. Constructors enforce this, but later remapping must preserve valid pairs.
- The byte emitters and translation-chain helpers are patch-sensitive. `s390_tchain_load64` deliberately avoids immediate-size optimization because later verification/patching depends on the exact `IIHF` + `IILF` sequence length and bytes.
- Conditional helper calls with non-void returns synthesize a sentinel integer return value on the skipped path. Only `RLPri_Int` is accepted in the visible code.
- Some sizes deliberately operate on wider data because unused high bits are ignored by upstream code. This is intentional for 1-byte/2-byte ALU and load-immediate cases but would be risky if callers later consumed the widened bits.
- The chunk ends in the middle of `s390_insn_xdirect_emit`, so patching invariants around the direct-exit sequence cannot be fully validated from this range alone.

## Unresolved Cross-Chunk References

- `s390_insn_xdirect_emit` continues after line 9746. The final indirect branch, conditional BRC backpatch, patchable-length calculation, and coordination with `chainXDirect_S390`/`unchainXDirect_S390` are outside this chunk.
- Public emission dispatch (`emit_S390Instr`) is outside this range, so this chunk defines many emit helpers but not the final tag-to-emitter dispatch table.
- `s390_insn_xindir_emit`, `s390_insn_xassisted_emit`, `s390_insn_evcheck_emit`, `s390_insn_profinc_emit`, and the high-level vector emitters are referenced by tags and constructors here but implemented after the requested range.
- `evCheckSzB_S390`, `patchProfInc_S390`, `chainXDirect_S390`, and `unchainXDirect_S390` are below line 9746; their exact validation and patching expectations must be reconciled with the helper sequences defined in this chunk.
- The source of `s390_host_has_lsc2`, `DISP20`, register-number macros, opcode constants, and all enum definitions is in included headers, not in this chunk.
- Instruction selection that creates these `s390_insn` objects is outside this file, so assumptions such as "1-byte and 2-byte comparisons are widened earlier" and "signed 8-byte divide does not occur here" depend on upstream isel code.


### chunk_8fbd753bd516_0002 lines 9747-10614

# Chunk Research: chunk_8fbd753bd516_0002

Source path: `sources/valgrind/VEX/priv/host_s390_defs.c`
Line range: 9747-10614

## Scope

This chunk is the final code-emission and runtime-patching section of the s390 host backend definitions file. It starts inside the tail of `s390_insn_xdirect_emit`, then covers emitters for indirect and assisted exits, event checks, profile-counter increments, vector operations, the top-level `emit_S390Instr` dispatcher, and public patching hooks for profile increments and direct-chain/unchain operations.

The file ends in this chunk. Earlier definitions for instruction constructors, register usage, pretty-printing, scalar/floating/DFP emitters, and the beginning of `s390_insn_xdirect_emit` are outside the requested range.

## APIs And Entry Points

- `emit_S390Instr(...)`: public backend entry point that emits machine code for one `s390_insn`, returns the byte count, and sets `*is_profinc` when a profile-increment template is emitted.
- `evCheckSzB_S390(void)`: public size query for `S390_INSN_EVCHECK`; must stay synchronized with `s390_insn_evcheck_emit`.
- `patchProfInc_S390(...)`: public post-translation patch hook for the `S390_INSN_PROFINC` template. It patches the placeholder 64-bit counter address and returns a `VexInvalRange`.
- `chainXDirect_S390(...)`: public runtime patch hook that rewrites an xdirect chain-me stub to jump directly to translated code, using either a short `BRCL` form or the original long load-and-branch form.
- `unchainXDirect_S390(...)`: public runtime patch hook that restores a previously chained xdirect site back to the dispatcher chain-me target.
- Static emit helpers in this chunk include `s390_xdirect_patchable_len`, `s390_insn_xindir_emit`, `s390_insn_xassisted_emit`, `s390_insn_evcheck_emit`, `s390_insn_profinc_emit`, `s390_insn_vec_amodeop_emit`, `s390_insn_vec_amodeintop_emit`, `s390_insn_vec_binop_emit`, `s390_insn_vec_triop_emit`, and `s390_insn_vec_replicate_emit`.
- The chunk also contains the final emitted branch for `s390_insn_xdirect_emit` and the conditional-branch fixup at the end of that function, but the function's setup begins before line 9747.

## Control Flow

- The visible tail of `s390_insn_xdirect_emit` emits `BCR always,tchain_scratch` after the patchable `s390_tchain_load64` sequence. If the xdirect is conditional, it backpatches the reserved 4-byte `BRC` at `ptmp` with the inverse condition and a halfword displacement over the xdirect sequence.
- `s390_insn_xindir_emit` asserts that `disp_cp_xindir` is present, optionally reserves a conditional skip branch, stores the dynamic destination register into the guest IA slot, loads the xindir dispatcher continuation into `S390_REGNO_TCHAIN_SCRATCH`, branches through it, and then backpatches the conditional skip.
- `s390_insn_xassisted_emit` follows the xindir shape but maps `IRJumpKind` to a `VEX_TRC_JMP_*` trace value, loads that value into `S390_REGNO_GUEST_STATE_POINTER`, then branches to the assisted dispatcher continuation. Unexpected jump kinds print the kind and panic.
- `s390_insn_evcheck_emit` emits fixed-size code: decrement the 32-bit dispatch counter with `ASI`; branch over failure when the counter remains non-negative; otherwise load `fail_addr` into `S390_REGNO_TCHAIN_SCRATCH` and branch through it. It asserts that its emitted length equals `evCheckSzB_S390()`.
- `s390_insn_profinc_emit` emits a patchable 64-bit immediate-load template with address zero followed by `AGSI +1` through the scratch register.
- The vector emitters are switch dispatchers from backend vector operation tags to concrete z/Architecture vector emit functions. Unsupported tags panic; `vec_binop` also prints the instruction before panicking.
- `emit_S390Instr` is a large switch over `insn->tag`. Each case delegates to the corresponding static emitter. The helper-call case treats `end == buf` as failure and jumps to the common panic path. The profinc case asserts this is the first profile increment reported through the passed flag.
- `chainXDirect_S390` first verifies the existing unchained long-form sequence, chooses a short or long patch form, writes the replacement, and returns the invalidation range. It intentionally forces a long form every 1024 short-form opportunities to preserve verifier coverage.
- `unchainXDirect_S390` recognizes either the short `BRCL` form with zero-filled padding or the long `s390_tchain_load64` plus `BR` form, verifies the expected target, then rewrites the site back to `BASR` plus `s390_tchain_load64(disp_cp_chain_me)` and conditionally re-emits `BCR`.

## State And Data Effects

- These routines write machine-code bytes into caller-provided code buffers and return updated buffer pointers or emitted byte counts.
- Transfer emitters update guest IA in guest state before leaving generated code. Xdirect stores an immediate guest destination; xindir and xassisted store the value from the instruction's destination HReg.
- Xassisted repurposes `S390_REGNO_GUEST_STATE_POINTER` to carry the VEX transfer-control reason to the dispatcher. This is intentional state transfer to the runtime continuation, not a normal guest-state pointer use.
- Event-check code mutates the guest state's dispatch counter and may branch to the guest state's fail address.
- Profile increment code mutates a counter address that is not known during translation; `patchProfInc_S390` installs that address later by modifying the immediate halves in the generated `IIHF`/`IILF` sequence.
- Direct chaining mutates already-emitted code in place. `chainXDirect_S390` replaces the patchable xdirect payload; `unchainXDirect_S390` restores the dispatcher form and rewrites the BASR that precedes the patchable load sequence.
- `chainXDirect_S390` owns a static `shortCTR` counter. The comment notes weak thread-safety; races only affect whether the short or long form is chosen, but the static is shared state.

## Dependencies

- All emission depends on lower-level `s390_emit_*` helpers defined earlier in the same file, including scalar branch/store/immediate helpers and many vector emitters such as `s390_emit_VA`, `s390_emit_VFCE`, `s390_emit_VPERM`, and `s390_emit_VREP`.
- Translation-chaining code depends on helpers just before this chunk: `s390_tchain_load64`, `s390_tchain_load64_len`, `s390_tchain_verify_load64`, `s390_tchain_patch_load64`, `s390_insn_is_BRCL`, `s390_insn_is_BR`, and `S390_BASR_LEN`.
- Instruction layout comes from `s390_insn` and its union variants in `host_s390_defs.h`. This chunk assumes constructors have populated the correct variant for each `insn->tag`.
- Transfer and event-check emitters depend on `s390_amode` operands being `S390_AMODE_B12`; constructors assert this, and the emitters assert it again before using base register plus displacement.
- Public patch functions depend on VEX runtime types and constants: `VexEndness`, `VexInvalRange`, `HWord`, `Addr`, `Addr64`, `IRJumpKind`, and `VEX_TRC_JMP_*`.
- Dispatch entry pointers are passed from the caller: `disp_cp_chain_me_to_slowEP`, `disp_cp_chain_me_to_fastEP`, `disp_cp_xindir`, and `disp_cp_xassisted`.
- Vector emitters depend on `s390_getM_from_size(size)` for element-size encoding and on tag enums whose ordering and meaning are defined in the header and selected by the instruction selector.

## Invariants And Assumptions

- `emit_S390Instr` asserts `sizeof(s390_insn) == 32`, preserving a backend storage-size constraint.
- Every emitted instruction must fit in the caller-provided `nbuf`; this is checked only after emission with `vassert(end - buf <= nbuf)`.
- Conditional transfer backpatches use halfword displacements and assert the skip range is positive and below `1 << 16`.
- Xdirect patching is tightly coupled to the byte layout emitted by `s390_insn_xdirect_emit`: `BASR` immediately precedes the patchable `s390_tchain_load64`, followed by a `BCR` through `S390_REGNO_TCHAIN_SCRATCH`.
- `s390_xdirect_patchable_len()` returns `s390_tchain_load64_len() + S390_BASR_LEN`, even though the line-9747 patchable region comment covers the load plus branch bytes. This coupling is used by short-form fill and verification; the BASR offset is handled explicitly in `unchainXDirect_S390`.
- The host endianness for chain and unchain is asserted to be `VexEndnessBE`.
- `patchProfInc_S390` asserts pointer size is 8 bytes and verifies that the profile increment template still loads zero into the scratch register before patching.
- Vector amode operations require no index register (`op2->x` is register 0). `vec_amodeop` also asserts a 12-bit unsigned displacement; `vec_amodeintop` does not assert that visible range in this chunk.
- Pairwise sum vector ops assert tag-specific legal element sizes. `S390_VEC_PERM` asserts vector size 16. Several other vector operations rely on constructors or instruction selection for legal sizes.

## Risks And Failure Modes

- The chunk performs in-place code mutation. Any drift between emission, verification, and patching byte layouts can corrupt generated code or make unchaining fail at runtime.
- The xdirect short-form patch writes a 6-byte `BRCL` and fills the remaining computed patchable length with `0x00` invalid opcodes. A mismatch in patchable length would either leave stale bytes or overwrite adjacent code.
- `unchainXDirect_S390` reads the `BRCL` displacement with `*(Int *)&p[2]`; this assumes the emitted instruction encoding and host access behavior match the surrounding s390 backend assumptions.
- `chainXDirect_S390` calculates branch displacement from byte pointers and divides by two. Odd byte deltas should not happen for valid instruction addresses, but the code does not separately assert alignment.
- The static `shortCTR` is intentionally not thread-safe. Concurrent patching could make the short-vs-long decision nondeterministic.
- `emit_S390Instr` ignores `mode64` and `archinfo_host` in this visible chunk. If future emission depends on those inputs, missing use here would need review.
- Xindir and xassisted obtain `cond` from `insn->variant.xdirect.cond` rather than their own variant fields. This works only because the union layouts place `cond` first in all three transfer variants; it is a fragile cross-variant dependency.
- `s390_insn_xassisted_emit` has no explicit null assertion for `disp_cp_xassisted` in this chunk, unlike xindir. It relies on callers passing a valid dispatcher continuation.
- Vector floating less-than and less-or-equal cases intentionally swap operands to express "compare higher" forms. The comments mark this as an assumption; a wrong interpretation would invert comparison results.
- Unsupported vector tags or jump kinds panic instead of falling back. That is appropriate for backend internal invariants but makes instruction selector coverage critical.

## Unresolved Cross-Chunk References

- Lines before 9747 contain the start of `s390_insn_xdirect_emit`, including its assertions for slow/fast chain-me continuations, guest IA update, fast/slow entry selection, BASR emission, and the first patchable byte marker.
- The lower-level emitters and verifier helpers used throughout this chunk are mostly defined earlier in the same source file.
- The constructors for `S390_INSN_XDIRECT`, `S390_INSN_XINDIR`, `S390_INSN_XASSISTED`, `S390_INSN_EVCHECK`, `S390_INSN_PROFINC`, and vector instructions are earlier in the file; they explain which variant fields are initialized before reaching this chunk.
- Register allocation metadata for the same instruction tags is earlier in `s390_insn_get_reg_usage` and `s390_insn_map_regs`.
- The instruction selector that chooses vector tags, transfer kinds, event-check amodes, and profile increments is outside this file section.
- Runtime dispatcher contracts for `disp_cp_*`, the `S390_REGNO_TCHAIN_SCRATCH` scratch register, and the special use of `%r1`/`BASR` during xdirect chaining are only partially documented by comments in and before this chunk.
- The file ends at line 10614, so there are no later source lines for additional cleanup or definitions.


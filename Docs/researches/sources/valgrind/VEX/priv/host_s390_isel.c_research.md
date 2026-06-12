# Research: sources/valgrind/VEX/priv/host_s390_isel.c

## Purpose

`host_s390_isel.c` lowers VEX IR basic blocks (`IRSB`) into S/390 backend pseudo-instructions (`s390_insn`) stored in an `HInstrArray`. It is the instruction selector for the S/390 host backend and handles scalar integer operations, binary floating point, decimal floating point, 128-bit register-pair values, vector operations, helper calls, dirty calls, memory operations, guest-state updates, atomic compare-and-swap, fences, exits, event checks, profiling increments, and translation chaining.

The selector is big-endian S/390-specific. It asserts host endianness is `VexEndnessBE` and emits only through the constructors declared in `host_s390_defs.h`.

## Important APIs/Data Structures

- `ISelEnv` carries all mutable selector state:
  - `type_env` for IR type lookup.
  - `code` for the accumulating `HInstrArray`.
  - `vregmap` and `vregmapHI` for stable IRTemp-to-virtual-register mappings.
  - `vreg_ctr` for allocating new virtual registers.
  - `hwcaps` for host facility gating.
  - `previous_bfp_rounding_mode` and `previous_dfp_rounding_mode` to avoid redundant FPC rounding-mode updates.
  - `old_value` and `old_value_valid` for constant tracking of selected guest-state fields.
  - `max_ga` and `chaining_allowed` for direct/indirect transfer selection.

- Guest-state tracking:
  - `get_guest_reg` maps offsets for `guest_IA`, `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, `guest_CC_NDEP`, `guest_SYSNO`, and `guest_counter` to internal tracked-register IDs.
  - Partial writes to tracked guest-state fields panic because they would invalidate simple constant tracking.

- Register allocation helpers:
  - `lookupIRTemp` and `lookupIRTemp128` read preallocated vreg mappings.
  - `newVRegI`, `newVRegF`, and `newVRegV` allocate integer, floating, and vector virtual registers.
  - `make_gpr` and `make_fpr` create fixed real registers for instructions with architectural constraints.

- Address-mode helpers:
  - `s390_isel_amode_wrk` recognizes constants and `Add64(base,const)` forms and selects `B12` or `B20` address modes where possible.
  - `s390_isel_amode`, `s390_isel_amode_short`, and `s390_isel_amode_b12_b20` enforce general, short-displacement, and no-index address-mode postconditions.

- Expression selectors:
  - `s390_isel_int_expr` and `s390_isel_int_expr_RMI` lower I8/I16/I32/I64 expressions to integer registers or register/memory/immediate operands.
  - `s390_isel_int128_expr` lowers I128 expressions to two integer registers.
  - `s390_isel_int1_expr` and `s390_isel_cc` lower I1 expressions either to sign-extended boolean registers or to S/390 condition codes.
  - `s390_isel_float_expr` and `s390_isel_float128_expr` lower F32/F64/F128 expressions.
  - `s390_isel_dfp_expr` and `s390_isel_dfp128_expr` lower D32/D64/D128 decimal floating-point expressions.
  - `s390_isel_vec_expr` lowers V128 vector expressions.

- Helper-call support:
  - `doHelperCall` validates helper arguments, evaluates arguments into temporary vregs, handles `IRExpr_GSPTR` and `IRExpr_VECRET`, computes optional guards, moves arguments to ABI GPRs, emits `s390_insn_helper_call`, and returns `RetLoc`/stack-adjust information.

- Rounding and condition conversion:
  - `set_bfp_rounding_mode_in_fpc`, `get_bfp_rounding_mode`, `set_dfp_rounding_mode_in_fpc`, and `get_dfp_rounding_mode` translate VEX IR rounding encodings to S/390 FPC or instruction-immediate encodings.
  - `convert_s390_to_vex_bfpcc` and `convert_s390_to_vex_dfpcc` transform S/390 floating compare condition codes into VEX compare-result encodings.

- Top-level APIs:
  - `s390_isel_stmt` lowers each `IRStmt`.
  - `iselNext` lowers the final block transfer.
  - `iselSB_S390` is the exported entry point that initializes the environment, allocates IRTemp vregs, emits event/profiling prologue pseudo-instructions, selects statements, selects the terminator, and returns the completed `HInstrArray`.

## Control Flow

The selector runs in a single pass over an `IRSB` after vreg maps are initialized:

1. `iselSB_S390` validates hardware capability bits and big-endian host mode.
2. It allocates one virtual register per scalar temporary and two virtual registers for 128-bit integer, BFP, and DFP temporaries. V128 temporaries receive vector virtual registers.
3. It emits an `EvCheck` pseudo-instruction first and optionally emits `ProfInc`.
4. It visits each non-null IR statement with `s390_isel_stmt`.
5. It emits the block terminator through `iselNext`.
6. It records the final virtual-register count on `env->code`.

Inside expression lowering, control flow is type-directed and pattern-driven:

- Integer lowering handles loads, constants, guest-state gets, helper calls, `ITE`, arithmetic/logical operations, multiply/divide forms using fixed register pairs, integer/BFP/DFP conversions, compare result conversion, vector element extraction, extension/truncation, not/negate/popcount/clz, and several hardware-specific optimizations such as MI3 ALU3 `ORC`, `ANDC`, `NAND`, and `NOR`.
- 128-bit integer lowering supports temp reads, 64-bit multiply/divide result pairs, `64HLto128`, and fixed r10/r11 register-pair sequences.
- BFP and DFP lowering use FPR virtual registers for scalar values and explicit high/low FPR pairs for 128-bit values. Some PFPO conversion forms use fixed FPRs f0/f2/f4/f6 plus GPR r1.
- Condition lowering emits comparisons or tests and returns an `s390_cc_t`, while boolean-register lowering materializes the condition via `s390_insn_cc2bool`.
- Vector lowering supports loads/stores with short address modes, vector constants via fill, element get/set, duplicate, pack/narrow, interleave/permute, compare, arithmetic, min/max/avg, multiply high/low/odd, 128-bit div/mod, shifts/rotates, pairwise sums, vector floating operations, and vector `ITE`.

Statement lowering handles:

- `Ist_Store`: selects address mode, uses memory-immediate or memory-copy special cases where legal, otherwise selects the data expression and emits store.
- `Ist_Put`: tracks selected guest-state constants to replace some updates with memory-add or low-word memory-immediate instructions; also uses safe memcpy for put(load) and non-overlapping put(get).
- `Ist_WrTmp`: lowers the RHS according to temp type and moves into the preassigned temp register(s).
- `Ist_Dirty`: invalidates tracked guest-state constants based on helper side effects, emits a guarded or unguarded helper call, and handles integer or V128 returns.
- `Ist_CAS`: lowers single- and double-width CAS using `s390_insn_cas` or `s390_insn_cdas`, with no-index address modes and fixed register-pair setup for double CAS.
- `Ist_Exit`: chooses `XDirect` for known boring exits when chaining is allowed, `XAssisted` when chaining is disallowed or jump kind requires dispatcher assistance, and computes fast-entry use from `dst > max_ga`.
- `Ist_MBE` emits a memory fence for `Imbe_Fence`.
- `Ist_IMark`, `Ist_NoOp`, `Ist_AbiHint`, and `Ist_PutI` emit no code.

## Dependencies

- VEX IR and type APIs from `libvex_ir.h` and `libvex.h`, including `IRSB`, `IRStmt`, `IRExpr`, `IRTemp`, `IRType`, `IROp`, `IRJumpKind`, `RetLoc`, and helpers such as `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, and IR node constructors.
- `libvex_s390x_common.h` for S/390 constants such as ABI argument count and return register numbers.
- `guest_s390_defs.h` for `S390X_GUEST_OFFSET`.
- `main_util.h` and `main_globals.h` for allocation/assertion/printing infrastructure, tracing flags, and `addHInstr`.
- `host_generic_regs.h` for `HReg`, register classes, virtual/real register helpers, and `HInstrArray`.
- `host_s390_defs.h` for all S/390 address-mode constructors, pseudo-instruction constructors, condition codes, hardware capability masks, and register helpers.

## Integration Points

- The output is not machine code. It is an `HInstrArray` of `s390_insn` pseudo-instructions consumed by later S/390 backend phases declared in `host_s390_defs.h`, especially register usage, register remapping, spilling/reloading, and emission.
- `iselSB_S390` is the backend entry point called by VEX for S/390 host instruction selection.
- Helper calls integrate with VEX ABI expectations: integer arguments are moved to GPRs r2 and upward, integer returns are read from `S390_REGNO_RETURN_VALUE`, and V128 helper returns are placed on the stack via `IRExpr_VECRET`.
- Translation chaining integrates through `s390_insn_xdirect`, `s390_insn_xindir`, `s390_insn_xassisted`, and the guest IA address mode passed to them.
- Event checking and profiling are inserted before selected block code via `s390_insn_evcheck` and `s390_insn_profinc`.
- Guest-state offset handling is central: loads/stores to guest state use `s390_amode_for_guest_state`, while tracked constant updates influence later generated code.

## Risks

- The selector relies on many fixed real registers: r1, r8/r9, r10/r11, f0/f2/f4/f6, f9/f11, f12/f14, and f13/f15. Any mismatch with register-usage modeling in later backend phases can produce allocator corruption or clobbered results.
- Address-mode restrictions are opcode-specific. CAS requires `B12`/`B20` without index, vector loads/stores need short displacement, and memcpy special cases require `B12`. Incorrect selection can fail emission or produce invalid S/390 instructions.
- Endianness assumptions are pervasive. Loads/stores require `Iend_BE`, vector element indexes use big-endian ordering, and 128-bit hi/lo handling assumes S/390 byte significance conventions.
- Rounding-mode caching only detects repeated `RdTmp` expressions, not semantic equivalence. It is conservative but easy to invalidate accidentally if future changes reorder or share rounding-mode expressions differently.
- Guest-state constant tracking is intentionally narrow and panics on partial writes to tracked fields. New guest-state update patterns must preserve or explicitly invalidate this tracking.
- Hardware capability checks are selective. Some optimizations are gated by `env->hwcaps` or host macros, so newly added instruction patterns must be gated consistently with emitter support and installed facilities.
- Many unhandled IR patterns call `vpanic` after printing the expression or statement. Backend coverage regressions will surface as hard selection failures rather than graceful fallback.

## Test/Build Signals

- A clean build of the S/390 VEX backend should catch signature drift between selector calls and `host_s390_defs.h` constructors.
- `VEX_TRACE_VCODE` output is a useful diagnostic signal because `addInstr` prints each selected pseudo-instruction when tracing is enabled.
- Regression tests should cover:
  - scalar integer arithmetic, comparisons, shifts, multiply/divide, `CLZ`, and `POPCNT`;
  - BFP and DFP arithmetic, conversions, rounding modes, and 128-bit register-pair paths;
  - vector loads/stores, element operations, shifts, permutation/interleave, integer vector arithmetic, vector floating operations, and V128 helper returns;
  - helper calls and dirty helpers with guards and guest-state side effects;
  - guest-state `Put` optimization paths for constants, memory immediates, memory adds, memcpy, and tracked invalidation;
  - CAS/CDAS paths and no-index address-mode lowering;
  - direct, indirect, assisted, conditional, call/return, and exceptional exits;
  - hardware-capability-gated patterns such as MI2 signed multiply, MI3 ALU3 operations, VX/VXE vector operations, and DFP/PFPO conversions.
- Runtime smoke tests should verify that selected blocks always start with event checks and that optional profiling increments remain patchable after emission.

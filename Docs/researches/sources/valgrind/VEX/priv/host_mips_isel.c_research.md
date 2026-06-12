# Research: sources/valgrind/VEX/priv/host_mips_isel.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cfd1927499f6_0001: lines 1-6886
- chunk_e5e1828434bf_0002: lines 6887-7541

## Synthesized Findings

### chunk_cfd1927499f6_0001 lines 1-6886

# Chunk Research: chunk_cfd1927499f6_0001

Source: `sources/valgrind/VEX/priv/host_mips_isel.c`
Line range: 1-6886

## Scope

This chunk covers the opening and bulk of Valgrind VEX's MIPS host instruction selector: global host-mode flags, `ISelEnv`, virtual-register helpers, stack/FCSR/MSA rounding helpers, helper-call marshaling, integer/address/condition expression selection, MSA V128 expression selection, 128-bit and 32-bit-mode 64-bit integer selection, floating-point expression selection, and the start of statement selection through the 32-bit-mode `I64` store case. The chunk ends mid-`iselStmt`, immediately after emitting the low half of a 64-bit store in 32-bit host mode.

## APIs And Entry Points Visible In This Chunk

- Global host selector flags:
  - `mode64`: whether the host selector targets MIPS64 register width.
  - `fp_mode64`: whether the host has 32 double-precision FP registers / 64-bit FPU mode.
  - `hwcaps_host`: host capability bits used for feature checks such as MIPS64R2.
  - `has_msa`: whether MIPS SIMD Architecture instructions are available.
- `ISelEnv`: carries immutable IR typing and temp-to-vreg maps, host capability/mode settings, chaining metadata, generated `HInstrArray`, and `vreg_ctr`.
- Register/temp helpers:
  - `lookupIRTemp`, `lookupIRTemp64`, `lookupIRTempPair`.
  - `newVRegI`, `newVRegD`, `newVRegF`, `newVRegV`.
  - `mk_iMOVds_RR` for integer register moves via `or`.
- Emission helpers:
  - `addInstr` appends a `MIPSInstr` to `env->code` and optionally pretty-prints under `VEX_TRACE_VCODE`.
  - `add_to_sp` / `sub_from_sp` adjust host stack pointer by small aligned offsets using `ADD/SUB` or `DADD/DSUB`.
- Expression selector families:
  - `iselWordExpr_R` and `_wrk` select I1/I8/I16/I32 and MIPS64 I64/I128 expressions into GPRs.
  - `iselWordExpr_RH`, `RH5u`, `RH6u`, `RH7u` select register-or-immediate operands for ALU and shift encodings.
  - `iselWordExpr_AMode` selects MIPS addressing modes for word-sized address expressions.
  - `iselCondCode` selects I1 condition expressions and stores an explicit condition value into guest state.
  - `iselV128Expr` selects V128 expressions into MSA vector registers.
  - `iselInt128Expr` handles I128 values in 64-bit host mode as two 64-bit GPRs.
  - `iselInt64Expr` handles I64 values in 32-bit host mode as two 32-bit GPRs.
  - `iselFltExpr` and `iselDblExpr` select F32/F64 expressions into host FP regs, with `iselFltExpr` delegating to double selection when `fp_mode64` is not appropriate.
- Helper-call API:
  - `doHelperCall` marshals guarded/unconditional helper calls into MIPS argument registers and returns a `RetLoc`.
  - `mightRequireFixedRegs` is used to decide whether helper arguments can be marshaled with the fast path.
- Statement selector:
  - `iselStmt` starts at line 6844; this chunk only includes its trace header and the start of `Ist_Store`.

## Control Flow

The selector uses wrapper/workhorse pairs. Public internal wrappers assert type/register-class invariants; `_wrk` functions perform recursive pattern matching over IR expression tags and `IROp` cases. Failure paths print the unreduced IR expression and `vpanic`.

`iselWordExpr_R_wrk` is the central scalar integer selector. It first handles `RdTmp`, `Load`, arithmetic/logical binary ops, shifts, comparisons, scalar arithmetic such as multiply/divide, FP comparison result synthesis, endian-sensitive conversion sequences, vector lane extraction, helper-backed DSP-style operations, unary casts/sign-extension/zero-extension/bit ops, `Get`, `ITE`, constants, `CCall`, and MIPS r6 rotate Qops. Many scalar paths recursively call `iselWordExpr_R`, `iselInt64Expr`, `iselInt128Expr`, `iselFltExpr`, `iselDblExpr`, or `iselV128Expr` depending on the IR type and host mode.

`iselWordExpr_AMode_wrk` recognizes `Add32/Add64(base,const16)` and `Add32/Add64(base,index)` forms, otherwise computes the whole address into a GPR and returns an offset-zero addressing mode. In MIPS64 mode it optionally requires 4-byte alignment for I32/I64 transfers before using a 16-bit immediate.

`doHelperCall` has fast and slow marshaling paths. The fast path is allowed only for unconditional calls, non-vector returns, and simple arguments that do not require fixed registers. The slow path computes arguments into temporaries first, then computes the guard and moves temps into argument registers. It supports integer returns and stack-relative V128 returns, rejects too many args, and contains assertions for unsupported or malformed cases such as V256 return handling and unexpected `GSPTR` in the fast path.

`iselCondCode_wrk` lowers supported I1 expressions by generating a compare or boolean operation into a GPR, storing that value to `COND_OFFSET(mode64)` in guest state, and returning a `MIPSCondCode` used by conditional helper calls/exits. It recognizes comparison binops, `Not1`, `CmpNEZ32`, MIPS64 `CmpNEZ64`, `And1/Or1`, and `RdTmp`.

`iselV128Expr_wrk` is a large MSA selector. It handles vector loads/gets, many unary integer and FP vector ops, binary integer vector arithmetic/comparison/packing/shuffling/shift ops, binary FP comparisons/min/max/sqrt, triop FP arithmetic/conversions/scaling with explicit MSA rounding-mode setup, vector constants, and vector `ITE` via MSA shuffle construction.

`iselInt128Expr_wrk` is only for MIPS64 mode and supports `RdTmp`, `MullU64/MullS64`, `64HLto128`, and `DivModU64to64/DivModS64to64`.

`iselInt64Expr_wrk` is only for 32-bit host mode and represents I64 as high/low GPRs. It handles loads, constants, guest-state gets, `ITE`, helper calls, 64-bit add/sub/logical operations, shifts, multiplication/division, FP-to-I64 conversion, MSA-assisted 64-bit division and lane extraction, sign/zero extension to 64, `Left64`, compare-word-nonzero, reinterpretation from F64, `Not64`, vector-to-I64 extraction, and F32-to-F16 dependency handling.

`iselFltExpr_wrk` and `iselDblExpr_wrk` lower scalar FP loads/gets, reinterpret casts, signed/unsigned integer conversions, unary FP ops, rounded arithmetic, sqrt, min/max on MIPS r6, fused multiply-add/subtract, scale operations through MSA, FP `ITE`, and `TruncF64asF32`. Rounding-mode-sensitive operations bracket instruction emission with save/set/restore helpers.

The visible `iselStmt` control flow begins by tracing, switches on `stmt->tag`, and handles `Ist_Store` for V128 stores, scalar integer stores, and 32-bit-host I64 stores. The F32/F64 and remaining statement cases are outside this chunk.

## State And Data Handling

- Virtual register allocation is monotonic through `env->vreg_ctr`; all selector wrappers assert returned registers are virtual and in the expected class.
- `ISelEnv` stores two temp maps: `vregmap` for primary registers and `vregmapHI` for the high half of I64/I128 pair temps. In 32-bit mode, I64 values are explicitly split; in 64-bit mode I64 values usually use one GPR and I128 uses a pair.
- Stack pointer adjustments are used as scratch space for:
  - Saving/restoring FCSR/MSACSR during temporary rounding-mode changes.
  - Moving values between GPRs and FPRs by store/load sequences.
  - Reinterpreting and splitting F64/I64 values in 32-bit mode.
  - Vector helper return storage in `doHelperCall`.
- Rounding-mode helpers translate IR rounding mode encoding to MIPS FCSR/MSACSR encoding with `(rm_IR ^ (rm_IR << 1)) & 3`, save old control state on the stack, set the new mode, and restore later.
- Guest state is accessed with `GuestStatePointer(mode64)` and architecture offsets such as `MSACSR_OFFSET(mode64)` and `COND_OFFSET(mode64)`.
- Endianness affects paired 32-bit stores/loads for FP/GPR reinterpretation and some guest-state value splits through `_MIPSEL` / `_MIPSEB` branches.
- MSA-dependent paths assert `has_msa`; r6-specific instruction selection is guarded by `#if (__mips_isa_rev >= 6)`.

## Dependencies

- VEX IR definitions and helpers from `libvex_ir.h`, including `IRExpr`, `IRStmt`, `IRType`, `IROp`, `IRConst`, `IRSB`, `typeOfIRExpr`, and `sizeofIRType`.
- VEX utility/runtime APIs from `libvex_basictypes.h`, `libvex.h`, `main_util.h`, and `main_globals.h`, including `vassert`, `vpanic`, `vex_printf`, `vex_traceflags`, and pretty-printers.
- Generic host support from `host_generic_regs.h` and `host_generic_simd64.h`.
- MIPS host definitions from `host_mips_defs.h`: `HReg`, `MIPSInstr_*` constructors, `MIPSAMode_*`, `MIPSRH_*`, register accessors such as `hregMIPS_GPR*`, `GuestStatePointer`, `StackPointer`, MIPS ALU/shift/FP/MSA opcode enums, `RetLoc`, and feature macros.
- Generic helper functions for some DSP-style operations: `h_generic_calc_HAdd8Ux4`, `h_generic_calc_HSub8Ux4`, `h_generic_calc_HSub16Sx2`, `h_generic_calc_QSub8Ux4`, `h_generic_calc_CmpNEZ16x2`, and `h_generic_calc_CmpNEZ8x4`.
- Compile-time architecture macros: `_MIPSEL`, `_MIPSEB`, `__mips_isa_rev`, and capability macro `VEX_MIPS_CPU_HAS_MIPS64R2`.

## Risks And Notable Behaviors

- `mode64`, `fp_mode64`, `hwcaps_host`, and `has_msa` are file-static globals as well as fields in `ISelEnv`. This chunk sometimes uses globals (`mode64`, `fp_mode64`, `hwcaps_host`, `has_msa`) and sometimes `env` fields. Correct initialization outside this chunk is critical.
- Several paths contain hard assertions or unsupported markers:
  - Helper calls reject more than `MIPS_N_REGPARMS` arguments.
  - Fast-path `Iex_GSPTR` and V256 return handling assert.
  - Some shift/type combinations such as I8 shifts and certain 16-bit left shifts are not implemented.
  - Many selector misses end in `vpanic`, so unsupported IR shapes abort rather than falling back.
- `iselCondCode_wrk` stores computed condition bits into guest state from inside expression selection. A source comment flags this as suspicious because host-side instruction selection generally should not mutate guest state except for `Get`/`Put`.
- Some code appears fragile or typo-prone:
  - `iselCondCode_wrk` checks `e->tag == Iex_Unop && e->Iex.Binop.op == Iop_Not1`; using the `Binop` union member under an `Iex_Unop` tag is suspicious.
  - `iselWordExpr_R_wrk` has an `Iop_F64toI32S` case inside the unary switch that also references `e->Iex.Binop.arg*`, which is suspicious in an `Iex_Unop` block.
  - `iselFltExpr_wrk` handles `Iex_Get` but tests `e->Iex.Load.ty` rather than deriving the get type, another suspicious union-member use.
  - `iselInt64Expr_wrk` zero-extension for `Iop_8Uto64/Iop_16Uto64` computes `mask` by comparing against `Iop_8Sto64`, likely selecting `0xFFFF` for both unsigned 8- and 16-bit cases.
  - `iselInt64Expr_wrk` `Iop_Sar64` calls `iselInt64Expr(&r_srcLo, &r_srcHi, ...)`, reversing the usual high/low parameter order used elsewhere.
  - In `iselDblExpr_wrk`, an `Iex_Qop` case for `Iop_I64StoF64` references `e->Iex.Binop.arg*` inside a Qop block.
- Stack scratch space assumes small aligned adjustments and balanced save/restore. Any early return between `set_MIPS_rounding_mode*` and `set_MIPS_rounding_default*` would be unsafe; visible paths mostly bracket directly, but this is high-risk code.
- Some MSA vector shift paths mix scalar and vector register variables in ways that rely on instruction constructor typing and may merit review, especially variable `ShlV128/ShrV128` handling.
- Endianness-specific code is spread across conversion and load/store paths; mismatched high/low ordering would cause silent data corruption.
- Many FP conversion and unsigned 64-bit FP conversions depend on MSA. On hosts without MSA, corresponding IR shapes assert rather than using a helper fallback.

## Unresolved Cross-Chunk References

- `iselStmt` continues after line 6886. The rest of `Ist_Store`, `Ist_Put`, `Ist_WrTmp`, `Ist_Dirty`, atomic/LLSC/CAS handling, exits, next-jump selection, and the public block-level entry point are outside this chunk.
- Initialization of `mode64`, `fp_mode64`, `hwcaps_host`, `has_msa`, construction of `ISelEnv`, temp maps, register classes for IR temps, and final `HInstrArray` return are outside this chunk.
- The correctness of `COND_OFFSET(mode64)`, `MSACSR_OFFSET(mode64)`, argument-register count `MIPS_N_REGPARMS`, and return-location conventions depends on definitions outside this file chunk.
- MIPS instruction constructors and their exact operand semantics are declared elsewhere, so this chunk cannot fully validate whether all `MIPSInstr_Msa*`, `MIPSInstr_Fp*`, and conditional move calls have valid register classes.
- Generic helper functions used for DSP-like operations are referenced but not defined here.
- The chunk starts at the file beginning, so there are no unresolved prior-source references within this file, but it depends heavily on headers for type and opcode definitions.


### chunk_e5e1828434bf_0002 lines 6887-7541

# Chunk Research: chunk_e5e1828434bf_0002

Source path: `sources/valgrind/VEX/priv/host_mips_isel.c`
Line range: 6887-7541

## Scope

This chunk is the tail of the MIPS VEX instruction selector. It starts in the middle of `iselStmt`'s `Ist_Store` case, then covers the remaining statement selectors, the `iselNext` basic-block terminator selector, and the public top-level `iselSB_MIPS` entry point. The selected code appends `MIPSInstr` nodes into an `HInstrArray` for MIPS32 or MIPS64 hosts.

The range is not self-contained at the start: lines 6844-6886 define the beginning of `iselStmt`, the `Ist_Store` switch case, `tyd`, `am_addr`, and integer/vector store handling. Lines 6887-7541 finish that case and all later logic.

## APIs And Exported Surface

- `iselSB_MIPS(const IRSB* bb, VexArch arch_host, const VexArchInfo* archinfo_host, const VexAbiInfo* vbi, Int offs_Host_EvC_Counter, Int offs_Host_EvC_FailAddr, Bool chainingAllowed, Bool addProfInc, Addr max_ga)` is the exported selector entry point in this chunk. It returns an `HInstrArray*` containing selected MIPS virtual instructions for one VEX `IRSB`.
- `iselNext(ISelEnv* env, IRExpr* next, IRJumpKind jk, Int offsIP)` is a static helper introduced in this chunk. It selects the final block transfer after all statements are processed.
- The chunk completes static `iselStmt(ISelEnv* env, IRStmt* stmt)`, handling statement tags `Ist_Store`, `Ist_Put`, `Ist_WrTmp`, `Ist_Dirty`, `Ist_LLSC`, `Ist_CAS`, `Ist_IMark`, `Ist_AbiHint`, `Ist_NoOp`, and `Ist_Exit`.
- It emits host instruction constructors from `host_mips_defs.h`, including `MIPSInstr_Store`, `MIPSInstr_FpLdSt`, `MIPSInstr_MsaMi10`, `MIPSInstr_MsaElm`, `MIPSInstr_LoadL`, `MIPSInstr_StoreC`, `MIPSInstr_Cas`, `MIPSInstr_XDirect`, `MIPSInstr_XIndir`, `MIPSInstr_XAssisted`, `MIPSInstr_EvCheck`, and `MIPSInstr_ProfInc`.
- It relies on helper selectors defined earlier in the file: `iselWordExpr_R`, `iselWordExpr_AMode`, `iselInt64Expr`, `iselInt128Expr`, `iselFltExpr`, `iselDblExpr`, `iselV128Expr`, and `iselCondCode`.

## Statement Selection

- `Ist_Store` continuation, lines 6887-6908: after earlier integer/vector store paths, this chunk handles floating stores. `Ity_F32` uses `iselFltExpr` and emits a 4-byte FP store. `Ity_F64` uses `iselFltExpr` on MIPS64 but `iselDblExpr` on MIPS32, emitting an 8-byte FP store in both cases. Unsupported data types fall through to statement failure.
- `Ist_Put`, lines 6911-6982: writes guest-state fields using `GuestStatePointer(mode64)` plus the IR guest offset. Integer-like `Ity_I8/I16/I32` and MIPS64 `Ity_I64` use `MIPSInstr_Store`. MIPS32 `Ity_I64` is split into low and high 32-bit stores at `offset` and `offset + 4`. `Ity_F32/F64` use FP stores, with MIPS32 `F64` selected through `iselDblExpr`. `Ity_V128` requires `has_msa`; little-endian builds require 8-byte aligned offsets and store with `MSA_D` using `offset >> 3`, while big-endian builds construct an address register and store with `MSA_B`.
- `Ist_WrTmp`, lines 6984-7050: materializes IR temporaries into preallocated virtual HRegs. Scalar integer temps use `mk_iMOVds_RR`. MIPS32 `Ity_I64` temps are represented by two 32-bit virtual regs via `lookupIRTemp64`; MIPS64 `Ity_I128` temps are represented by a pair via `lookupIRTempPair`. `Ity_F32` and `Ity_F64` are copied with FP unary moves. `Ity_V128` requires MSA and uses `MSA_MOVE`.
- `Ist_Dirty`, lines 7052-7139: validates helper-call return type, calls `doHelperCall`, then parks the return in the destination temp. Void returns assert no return location and no stack adjustment. Integer returns are taken from `$v0` (`hregMIPS_GPR2`); MIPS32 `Ity_I64` uses `$v0/$v1` (`GPR2/GPR3`) into the temp's low/high pair. `Ity_V128` requires an `RLPri_V128SpRel` stack return, loads the vector from `StackPointer(mode64) + rloc.spOff`, and restores the stack with `add_to_sp(addToSp)`.
- `Ist_LLSC`, lines 7141-7188: implements load-linked and store-conditional for `Ity_I32`, plus `Ity_I64` only in MIPS64 mode. MIPS32 addresses must be `Ity_I32`. LL emits `MIPSInstr_LoadL`; SC first copies the store data into the result temp register, then emits `MIPSInstr_StoreC`, relying on SC to overwrite that register with the success/failure result.
- `Ist_CAS`, lines 7190-7203: handles only single-word CAS where `oldHi == IRTemp_INVALID`. It selects `oldLo`, `addr`, `expdLo`, and `dataLo`, then emits a 4-byte or 8-byte `MIPSInstr_Cas` based on `oldLo`'s type. Double-width CAS is ignored by this case and returns without emitting code.
- `Ist_IMark`, `Ist_AbiHint`, and `Ist_NoOp`, lines 7205-7219: intentionally emit no executable code.
- `Ist_Exit`, lines 7221-7287: selects conditional exits. It validates constant destination width against `mode64`, selects the guard condition with `iselCondCode`, and builds a guest-PC writeback address from `offsIP` and `GuestStatePointer`. `Ijk_Boring` and `Ijk_Call` to known destinations use `MIPSInstr_XDirect` when chaining is allowed, otherwise `MIPSInstr_XAssisted`. Other recognized assisted jump kinds emit `XAssisted`; unrecognized kinds go to `stmt_fail`.
- `stmt_fail`, lines 7293-7296: prints the failing statement tag and pretty-printed IR statement, then panics.

## Terminator Selection

- `iselNext` mirrors much of `Ist_Exit` for the block's mandatory final transfer. It traces the final `PUT(offsIP)` when `VEX_TRACE_VCODE` is enabled.
- Constant `next` plus `Ijk_Boring` or `Ijk_Call` selects a direct transfer. With chaining enabled it emits `MIPSInstr_XDirect` and computes `toFastEP` by comparing the destination address against `env->max_ga`; without chaining it computes the destination into a register and emits `XAssisted`.
- `Ijk_Boring`, `Ijk_Ret`, and `Ijk_Call` for arbitrary `next` expressions select the destination into a register. Chaining emits `MIPSInstr_XIndir`; otherwise it emits `XAssisted` with `Ijk_Boring`.
- Assisted final jump kinds recognized here are `Ijk_ClientReq`, `Ijk_EmFail`, `Ijk_EmWarn`, `Ijk_NoDecode`, `Ijk_NoRedir`, `Ijk_SigBUS`, `Ijk_SigILL`, `Ijk_SigTRAP`, `Ijk_SigFPE_IntDiv`, `Ijk_SigFPE_IntOvf`, `Ijk_Sys_syscall`, and `Ijk_InvalICache`.
- If no terminator case matches, the function prints the unresolved next expression and jump kind and asserts.

## Top-Level Selection Flow

- `iselSB_MIPS` starts by copying host hardware capabilities from `archinfo_host`, checking that the host arch is MIPS32 or MIPS64, checking that the processor company ID is one of the accepted MIPS/Cavium/Broadcom/NetLogic/Ingenic/legacy IDs, and checking host endianness.
- It sets file-scope selector mode state: `mode64`, `fp_mode64`, `has_msa`, and `hwcaps_host`. It also initializes an `ISelEnv` with matching per-block fields.
- It creates the output instruction array with `newHInstrArray`, attaches the block type environment, allocates `vregmap` and `vregmapHI` arrays sized to `bb->tyenv->types_used`, and records `chainingAllowed` and `max_ga`.
- It preallocates virtual registers for every IR temporary. Integer temps become `HRcInt64` on MIPS64 and `HRcInt32` on MIPS32. MIPS32 `Ity_I64` receives a primary low register plus a high register in `vregmapHI`; MIPS64 `Ity_I128` similarly receives two 64-bit integer registers. `Ity_F32` maps to `HRcFlt64` on MIPS64 and `HRcFlt32` on MIPS32; `Ity_F64` maps to `HRcFlt64`; `Ity_V128` maps to `HRcVec128`.
- It emits `MIPSInstr_EvCheck` as the first instruction using the host event-counter and fail-address offsets from `GuestStatePointer`. If `addProfInc` is set, it emits a placeholder `MIPSInstr_ProfInc` that will be patched later by profiling support.
- It iterates all `bb->stmts` through `iselStmt`, then selects the final terminator through `iselNext`, stores the final virtual-register count in `env->code->n_vregs`, and returns the instruction array.

## State And Data Effects

- The primary mutated state is `env->code`, via repeated `addInstr`, and `env->vreg_ctr`, via top-level temp allocation and earlier helper-created scratch regs.
- File-scope globals `mode64`, `fp_mode64`, `hwcaps_host`, and `has_msa` are assigned in `iselSB_MIPS` and then used by this chunk's statement/terminator selection and earlier helpers. This makes selector state process-global rather than purely local to `ISelEnv`.
- `env->vregmap` and `env->vregmapHI` are allocated with `LibVEX_Alloc_inline`; ownership follows VEX allocation conventions outside this chunk.
- Guest state writes are represented as stores relative to fixed host register `GuestStatePointer(mode64)`, defined in `host_mips_defs.h` as MIPS GPR23.
- Stack effects are limited in this chunk to vector helper returns: `doHelperCall` may leave stack space for vector returns, and `Ist_Dirty` restores it with `add_to_sp`. The stack pointer is `StackPointer(mode64)`, MIPS GPR29.
- Control-flow effects are represented by pseudo-instructions `XDirect`, `XIndir`, and `XAssisted`, each carrying the address mode used to update guest IP before leaving the block.

## Dependencies

- IR typing and shapes come from VEX IR APIs: `IRSB`, `IRStmt`, `IRExpr`, `IRDirty`, `IRCAS`, `IRType`, `IRTemp`, `IRJumpKind`, `typeOfIRExpr`, `typeOfIRTemp`, `sizeofIRType`, pretty-printers, and constructors such as `IRExpr_Const`.
- Host register and instruction abstractions come from `host_generic_regs.h` and `host_mips_defs.h`: `HReg`, `HInstrArray`, `RetLoc`, `RLPri_*`, register classes, `GuestStatePointer`, `StackPointer`, `$v0/$v1` helpers, `MIPSAMode_IR`, and all `MIPSInstr_*` constructors.
- Helper-call ABI handling depends on earlier `doHelperCall`, including argument marshalling, conditional helper-call guards, return-location selection, and stack adjustment.
- Expression lowering depends on earlier selector helpers for integer, floating, vector, addressing-mode, and condition-code selection.
- Hardware capability macros `VEX_MIPS_HOST_FP_MODE`, `VEX_MIPS_PROC_MSA`, `VEX_MIPS_COMP_ID`, and processor-company constants determine accepted hosts and feature-gated vector paths.

## Risks And Failure Modes

- The chunk starts mid-`Ist_Store`; interpreting line 6887 alone requires earlier code to know that integer, vector, and MIPS32 split-I64 store paths have already returned.
- MIPS32 64-bit store ordering differs by path: generic `Ist_Store` stores `vHi` at offset 0 and `vLo` at offset 4 in lines just before the chunk, while `Ist_Put` in this chunk stores `vLo` at `offset` and `vHi` at `offset + 4`. This may be intentional because guest-state layout and memory endianness paths differ, but it is a cross-chunk point to verify.
- `Ist_CAS` silently returns for double-width CAS (`oldHi != IRTemp_INVALID`) and for unsupported `oldLo` types. If such IR can reach this backend, it may produce a missing-code-generation bug rather than `stmt_fail`.
- `Ist_LLSC` is explicitly labeled a temporary MIPS solution; the comment warns that reading the locked address between LL and SC can make SC fail. Any added instrumentation or helper sequence around LL/SC must preserve that constraint.
- `Ist_Dirty` accepts `Ity_V128` returns but rejects `Ity_F32/F64`, `Ity_I1`, and other types by falling to `stmt_fail`. Upstream IR lowering must avoid those helper return types for this backend.
- `Ity_V128` paths assert `has_msa`. If vector IR reaches a non-MSA MIPS host, the selector aborts rather than lowering through scalar code.
- `MIPSInstr_MsaMi10` has a signed 10-bit immediate field, but the big-endian `Ist_Put` vector path only asserts the offset fits 15 bits before materializing an address with an immediate ALU op. The exact immediate validity is split between the ALU helper and MSA helper definitions outside this chunk.
- `Ist_Exit` and `iselNext` jump-kind support lists are almost, but not exactly, identical: `Ist_Exit` includes `Ijk_Yield`, while `iselNext` includes `Ijk_SigILL`. The comments say to keep them in sync, so this mismatch is an important maintenance risk.
- `iselSB_MIPS` ignores `vbi`; ABI decisions are handled elsewhere or fixed for this backend. Any future ABI option exposed through `VexAbiInfo` would not affect selection unless this function is updated.
- `iselSB_MIPS` assigns `env->hwcaps` twice and relies on file-scope `mode64` in many helpers despite also carrying `env->mode64`. This duplicated state can become inconsistent if the selector is ever made reentrant or used concurrently.

## Unresolved Cross-Chunk References

- Lines 6844-6886 are needed for the full `iselStmt` prologue and the beginning of `Ist_Store`, including `tyd`, `am_addr`, V128 store handling, integer stores, and the MIPS32 split-I64 memory store path.
- Earlier helper definitions are needed to know exact instruction sequences emitted by expression selection, addressing-mode selection, condition-code selection, helper calls, virtual-register creation, and stack adjustment.
- `host_mips_defs.h` and `host_mips_defs.c` define the semantics, register uses, printing, register allocation metadata, and final emission behavior for the `MIPSInstr_*` constructors used here.
- The actual VEX dispatcher and register-allocation pipeline that call `iselSB_MIPS`, allocate real registers, patch profile counters, and encode chain/assisted exits are outside this chunk.
- The intended handling of double-width CAS, vector IR on non-MSA hosts, and the `Ist_Exit`/`iselNext` jump-kind mismatch requires confirmation from neighboring chunks or backend tests.


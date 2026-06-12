# Research: sources/valgrind/VEX/priv/host_x86_isel.c

## Purpose

`host_x86_isel.c` is the VEX x86 host instruction selector. It translates a typed VEX `IRSB` into an `HInstrArray` of x86 host pseudo-instructions, using VEX virtual registers and x86-specific addressing, integer, x87 floating-point, and SSE instruction forms. The file is host-specific and assumes a 32-bit little-endian x86 host with `%ebp` pointing at guest state and `%esp` available for temporary call/format-conversion storage.

The public entry point is `iselSB_X86()`. It validates the host architecture and advertised x86 hardware capabilities, allocates virtual registers for every IR temporary, emits an event check and optional profiling increment, lowers each `IRStmt`, lowers the block terminator, records the number of virtual registers used, and returns the completed host instruction array.

## Important APIs and Data Structures

The central state object is `ISelEnv`. It carries immutable selection context plus mutable emission state:

- `type_env`: the IR type environment used for expression and temporary type checks.
- `vregmap` and `vregmapHI`: maps from `IRTemp` to primary virtual `HReg`; `vregmapHI` holds the high 32-bit virtual register for `Ity_I64` temporaries.
- `hwcaps`: x86 host capability flags used to gate SSE1/SSE2-dependent vector lowering.
- `chainingAllowed` and `max_ga`: block-transfer policy and forward-edge detection for direct chaining.
- `code`: the `HInstrArray` being emitted.
- `vreg_ctr`: monotonically increasing virtual register allocator state.

Important helper APIs include:

- `lookupIRTemp()` and `lookupIRTemp64()` for retrieving mapped virtual registers.
- `newVRegI()`, `newVRegF()`, and `newVRegV()` for allocating virtual integer, x87/F64, and vector registers.
- `addInstr()` for appending an `X86Instr` to the output and optionally tracing selected code.
- `mk_iMOVsd_RR()` and `mk_vMOVsd_RR()` for canonical int/vector register-register moves.
- `add_to_esp()`, `sub_from_esp()`, and `advance4()` for stack-pointer adjustment and two-word memory references.
- `genGuestArrayOffset()` for lowering `GetI`/`PutI` guest-register-array indexing into x86 addressing.

The selector is organized into typed expression families. Each public wrapper calls a `_wrk` implementation and then validates returned register classes or operand shapes:

- `iselIntExpr_R`, `iselIntExpr_RMI`, `iselIntExpr_RI`, `iselIntExpr_RM`, and `iselIntExpr_AMode` lower 8/16/32-bit integer expressions into register or x86 operand/address forms.
- `iselInt64Expr` lowers 64-bit integer expressions into high/low 32-bit register pairs.
- `iselCondCode` lowers `Ity_I1` expressions by emitting flag-producing instructions and returning the x86 condition code that represents truth.
- `iselFltExpr` and `iselDblExpr` lower `F32` and `F64` expressions through x87-style floating registers.
- `iselVecExpr` lowers `V128` expressions through SSE registers and helper calls.

Helper-call lowering is concentrated in `doHelperCall()`, `pushArg()`, `mightRequireFixedRegs()`, and `callHelperAndClearArgs()`. `doHelperCall()` handles normal stack arguments, up to three x86 `regparm` arguments in `%eax/%edx/%ecx`, `IRExpr_GSPTR()`, and stack-based vector returns via `IRExpr_VECRET()`. Return placement is described by `RetLoc` values such as `RLPri_Int`, `RLPri_2Int`, and `RLPri_V128SpRel`.

## Control Flow

Top-level control starts in `iselSB_X86()`. It constructs `ISelEnv`, maps each IR temporary to a virtual register class based on the IR type, emits `X86Instr_EvCheck`, optionally emits `X86Instr_ProfInc`, visits every statement with `iselStmt()`, then emits the final transfer with `iselNext()`.

`iselStmt()` is the statement dispatcher:

- `Ist_Store` lowers little-endian memory stores for integer, floating-point, 64-bit pair, and `V128` data.
- `Ist_Put` and `Ist_PutI` store guest state through `%ebp` or an indexed guest-state array address.
- `Ist_WrTmp` assigns selected expression results into the virtual register(s) preassigned to an `IRTemp`; it special-cases `Add32` into `LEA` where possible.
- `Ist_Dirty` marshals dirty-helper calls and parks returned values in the destination temporary.
- `Ist_MBE` emits memory fences for `Imbe_Fence`.
- `Ist_CAS` emits singleton or double compare-and-swap sequences using fixed x86 registers.
- `Ist_IMark` and `Ist_NoOp` emit no executable code.
- `Ist_Exit` lowers conditional exits either as direct chained exits for boring constant destinations or as assisted exits for side exits and special jump kinds.

`iselNext()` handles the basic block terminator. Constant boring/call targets may become `X86Instr_XDirect`, with the `toFastEP` flag set for known forward edges beyond `max_ga`. Dynamic boring, return, and call targets use `X86Instr_XIndir` when chaining is allowed, or `X86Instr_XAssisted` otherwise. Exceptional or system jump kinds always use assisted transfer.

Expression selection is recursive. Integer selectors prefer direct x86 operand forms where possible: constants become immediates, guest-state `GET` and little-endian 32-bit loads can become memory operands, and address expressions are folded into `X86AMode_IR` or `X86AMode_IRRS`. Unsupported patterns fall through to `vpanic()` after printing the offending IR expression.

Condition-code lowering is deliberately flag-oriented. It emits `test`, `cmp`, `xor`, `or`, or helper-call sequences and returns the x86 condition code that a later `Set32`, `CMov32`, `XDirect`, or call guard should consume. This avoids materializing boolean values unless an `Ity_I1` result is explicitly written to a temporary.

64-bit integer lowering is pair-based because the host is 32-bit. Arithmetic and logic are split across high/low halves with carry/borrow handling. Multiplication, division, and some shifts use fixed `%eax`, `%edx`, and `%ecx` conventions. Several 64-bit SIMD-like operations use generic helper functions returning results in `%edx:%eax`.

Floating-point lowering uses x87 pseudo-instructions. The file maintains a default x87 control word of `0x027F`, sets rounding mode around IR operations that require explicit rounding, and restores the default afterward. Reinterpretation between integer and floating types commonly uses temporary stack slots.

Vector lowering is guarded by host capability macros inside `iselVecExpr_wrk()`. Basic vector loads, stores, constants, and logical ops require SSE1 availability; many integer lane operations and 64-bit floating lane operations require SSE2. Operations missing direct x86/SSE support are lowered through generic helper functions by constructing aligned stack work areas and passing result/operand pointers through `regparm` registers.

## Dependencies

This file directly includes VEX core and host back-end headers:

- `libvex_basictypes.h`, `libvex_ir.h`, and `libvex.h` for VEX primitive types, IR node definitions, `IRSB`, `IRExpr`, `IRStmt`, `IRType`, `IRJumpKind`, callee metadata, and architecture/ABI metadata.
- `ir_match.h` for pattern matching helpers used to recognize compound IR expression forms.
- `main_util.h` and `main_globals.h` for allocation, tracing, assertions, panic/reporting utilities, and global trace flags.
- `host_generic_regs.h`, `host_generic_simd64.h`, and `host_generic_simd128.h` for generic host helpers used when x86 lacks a direct instruction sequence for SIMD-like operations.
- `host_x86_defs.h` for `X86Instr`, `X86AMode`, `X86RMI`, `X86RI`, `X86RM`, x86 register constructors, x86 condition codes, ALU/SSE/x87 operation enums, and instruction constructors.

Runtime helper dependencies include many `h_generic_calc_*` functions for 64-bit packed-SIMD emulation and `h_generic_calc_GetMSBs8x8`. The selector assumes helper ABI details locally, usually documenting expected signatures and whether helpers are `regparm` functions before emitting pushes or `X86Instr_Call`.

The file depends on x86 ABI conventions: 32-bit pointers, `%eax/%edx/%ecx` for `regparm`, `%edx:%eax` for 64-bit integer returns, `%ebp` for guest-state access, and little-endian memory layout. It also depends on later VEX phases to allocate real registers, honor fixed-register uses encoded in host instructions, assemble pseudo-instructions, patch profiling counters, and implement chaining/assisted transfer semantics.

## Integration Points

`iselSB_X86()` is called by the VEX host back end after IR generation and before register allocation/assembly. The produced `HInstrArray` is the x86 virtual-code stream consumed by downstream host-code phases.

The selector integrates with guest state through `%ebp`-relative `X86AMode_IR` addressing. `Iex_Get`, `Ist_Put`, `GetI`, and `PutI` directly encode guest-state offsets, with indexed array access constrained to the shapes generated by the x86 front end.

Control-flow integration occurs through `X86Instr_EvCheck`, `X86Instr_XDirect`, `X86Instr_XIndir`, and `X86Instr_XAssisted`. The selector decides when direct chaining is legal and when a jump kind must be routed through assisted dispatcher logic.

Helper integration occurs in three places: IR `CCall` expressions, dirty statements, and internal generic SIMD helper fallbacks. All require precise stack adjustment and return-location handling so that later register allocation and code emission preserve call ABI assumptions.

Hardware-capability integration is localized to `hwcaps`. `iselSB_X86()` validates that only supported x86 capability bits are present, and `iselVecExpr_wrk()` rejects vector patterns when the current host lacks required SSE support.

## Risks

The largest correctness risks are ABI and fixed-register interactions. Helper calls can use `%eax/%edx/%ecx` for register arguments, while expression selection can also require fixed registers for shifts, multiply/divide, and calls. `doHelperCall()` mitigates this for complex `regparm` arguments by first computing them into virtual registers, but the file itself notes a TODO that conditional calls and fast register-parameter marshalling need caution.

Flag lifetime is another sensitive area. `iselCondCode()` returns a condition code after emitting flag-setting code, and callers must emit flag-consuming instructions before anything clobbers flags. Some sequences explicitly rely on paired conditional moves not changing flags.

Stack discipline is delicate. The selector uses `%esp` for helper arguments, vector-return slots, x87 format conversions, reinterpret casts, SSE lane manipulation, and aligned helper work areas. Incorrect `add_to_esp()`/`sub_from_esp()` pairing or mismatched return-space cleanup would corrupt calls or later temporary stack accesses.

x87 control-word handling is easy to regress. Several conversions and rounding-sensitive operations set the rounding mode and then restore `DEFAULT_FPUCW`; comments mark some floating operations with `XXXROUNDINGFIXME`, meaning selected code may still have known precision/rounding limitations or deferred cleanup.

SSE capability gating must stay synchronized with emitted instructions. Many vector operations require SSE2, but a few are intentionally SSE1-compatible or use helper fallbacks. Adding or changing vector lowering without the appropriate `REQUIRE_SSE1`/`REQUIRE_SSE2` check can generate illegal host code on older x86 hosts.

Unsupported or unexpected IR shapes generally `vpanic()` rather than falling back to a universal lowering path. This is appropriate for a backend selector but means front-end changes, new IR ops, big-endian loads/stores, or non-x86 guest assumptions can surface as hard failures.

The file contains several comments indicating intentionally poor code generation or copied/fragile algorithms, especially around 64-bit arithmetic shifts, vector helper fallback, byte-lane shifts, and x87 precision rounding. These are maintenance hotspots because small rewrites can alter observable IR semantics.

## Test and Build Signals

No build or test command was run for this research item; the work was source inspection only.

Useful validation signals for future changes to this file would include:

- Building the VEX x86 host backend with compiler warnings enabled, because many errors in this file surface as enum/type or constructor mismatches.
- Running IR-to-host-code translation tests for x86-host integer arithmetic, guest-state access, conditional exits, dirty helper calls, CAS, and memory fences.
- Running floating-point conversion and rounding tests that stress x87 control-word transitions and stack-based reinterpretation paths.
- Running vector tests across different x86 hardware capability configurations, especially baseline/no-SSE rejection, SSE1-only paths, and SSE2-only integer lane operations.
- Exercising helper-call paths with zero, stack, `regparm`, guarded, 64-bit return, and `V128` stack-return cases.
- Enabling VEX virtual-code tracing (`VEX_TRACE_VCODE`) when debugging selection changes, since `addInstr()` and `iselStmt()` print IR and selected host pseudo-instructions under that flag.

# Research: sources/valgrind/VEX/priv/host_arm_isel.c

## Purpose

`host_arm_isel.c` is the VEX instruction selector for 32-bit little-endian ARM hosts. It lowers a VEX `IRSB` into an `HInstrArray` of ARM host instructions by selecting integer, floating-point, NEON, memory, helper-call, and control-transfer operations. The top-level entry point is `iselSB_ARM`, which builds the selection environment, maps every IR temporary to virtual host registers, emits the required event check/profiling instructions, lowers all IR statements, lowers the block terminator, and records the final virtual-register count for later register allocation.

The file assumes generated code runs with a default VFP FPSCR state, represented by `DEFAULT_FPSCR == 0`: exceptions masked, round-to-nearest, non-vector mode, NZCV cleared, and flush-to-zero disabled. Floating-point conversions that need a dynamic IR rounding mode temporarily rewrite FPSCR and then restore it.

## Important APIs and Data Structures

The central data structure is `ISelEnv`. It carries the immutable input context (`IRTypeEnv`, IRTemp-to-HReg maps, host hardware capability bits, chaining policy, and maximum guest address) plus mutable output state (`HInstrArray* code` and a virtual-register counter). `vregmap` stores the primary virtual register for each IR temporary; `vregmapHI` stores the high 32-bit register only for non-NEON 64-bit integer temporaries. With NEON available, `Ity_I64` temporaries are represented as `HRcFlt64`; without NEON they are represented as paired `HRcInt32` registers.

Register allocation helpers include `lookupIRTemp`, `lookupIRTemp64`, and `newVRegI/newVRegD/newVRegF/newVRegV`, which allocate virtual registers of `HRcInt32`, `HRcFlt64`, `HRcFlt32`, and `HRcVec128`. `addInstr` appends an `ARMInstr` to the host instruction array and prints it when `VEX_TRACE_VCODE` is enabled.

The expression selector is split by result form and type. `iselIntExpr_R`, `iselInt64Expr`, `iselDblExpr`, `iselFltExpr`, `iselNeon64Expr`, and `iselNeonExpr` produce virtual registers for scalar integer, 64-bit integer pairs, F64, F32, 64-bit NEON/D-register values, and 128-bit NEON/Q-register values. Address/immediate selectors such as `iselIntExpr_AMode1`, `iselIntExpr_AMode2`, `iselIntExpr_AModeV`, `iselIntExpr_AModeN`, `iselIntExpr_RI84`, and `iselIntExpr_RI5` try to fold IR expressions into ARM addressing or immediate forms before falling back to temporary registers.

Helper-call selection is centralized in `doHelperCall` and `doHelperCallWithArgsOnStack`. These marshal VEX helper arguments into ARM ABI registers `r0` through `r3`, handle selected `I32`, `I64`, and vector-return cases, emit `ARMInstr_Call`, and report return locations through `RetLoc`. `mightRequireFixedRegs` is the conservative predicate used to decide whether helper arguments can be evaluated directly into real argument registers or must be staged through virtual temporaries.

## Control Flow

`iselSB_ARM` first validates that the host architecture is `VexArchARM` and little-endian. It allocates virtual registers for all IR temporaries from the block type environment, installs the event check as the first instruction with `ARMInstr_EvCheck`, optionally emits `ARMInstr_ProfInc`, then calls `iselStmt` for each IR statement. Finally it calls `iselNext` for the block's `next` expression and jump kind.

`iselStmt` is the statement dispatcher. It handles little-endian `Ist_Store`, guarded `Ist_StoreG` and `Ist_LoadG`, guest-state `Ist_Put`, temporary writes, dirty helper calls, load-linked/store-conditional, memory barrier events, instruction marks, no-ops, and conditional exits. It selects the appropriate expression selector based on IR type, emits typed ARM memory operations, and uses `stmt_fail` plus `vpanic` for unsupported IR shapes.

Expression lowering is recursive. Address selectors fold simple `Add32`/`Sub32` constant-offset patterns into ARM load/store modes, condition selection emits comparisons/tests and returns an `ARMCondCode`, and register selectors emit one or more `ARMInstr_*` nodes for arithmetic, shifts, conversions, loads, guest-state reads, helper calls, and `ITE` conditional moves. Unsupported expressions are printed and end in `vpanic`, making type and pattern coverage an explicit runtime invariant.

Control-transfer lowering is split between `Ist_Exit` and `iselNext`. Direct boring/call/return exits can become `ARMInstr_XDirect` when chaining is allowed. Forward direct edges, detected by comparing the destination with `env->max_ga`, request the fast entry point to avoid the destination event check. Indirect boring/call/return transfers use `ARMInstr_XIndir` when chaining is allowed, otherwise assisted transfers. Non-boring jump kinds such as client requests, no-decode, no-redirection, syscalls, instruction-cache invalidation, and yield use `ARMInstr_XAssisted`.

## Dependencies

The file depends on VEX IR definitions and type utilities from `libvex_basictypes.h`, `libvex_ir.h`, and `libvex.h`. It uses `ir_match.h` for pattern matching in selected NEON expression cases. Host-independent support comes from `main_util.h`, `main_globals.h`, `host_generic_regs.h`, and `host_generic_simd64.h`; the latter supplies scalar helper functions for 32-bit SIMD operations not directly selected as ARM instructions. ARM-specific instruction constructors, registers, addressing modes, condition codes, NEON/VFP operation enums, hardware capability macros, and ABI constants come from `host_arm_defs.h`.

The generated instruction stream uses `ARMInstr_*` constructors extensively: scalar loads/stores, ALU operations, shifts, conditional moves, VFP transfers/conversions/arithmetic, NEON unary/binary/shift/load-store operations, calls, memory fences, exclusive load/store, and exits. Fixed ARM registers have special meaning: `r8` is the guest-state pointer, `r13` is the stack pointer, `r0` to `r3` are helper-call argument/return registers, and selected exclusive/multiply sequences also use fixed registers such as `r2`, `r3`, and `r4`.

## Integration Points

The main integration point is `iselSB_ARM`, which is called by VEX's ARM-host backend after IR generation and before register allocation and emission. Its output `HInstrArray` records virtual host instructions plus `n_vregs`, which downstream host register allocation and final assembly emission depend on.

Guest-state access integrates through `r8` plus fixed offsets. `Iex_Get` and `Ist_Put` load from or store to guest-state memory, while exits write the guest program counter at `offsIP` through an ARM addressing mode based on `r8`. The event-check offsets passed into `iselSB_ARM` are also represented as `r8`-relative addresses.

Helper calls integrate with the VEX helper-call ABI. `Iex_CCall` and `Ist_Dirty` both delegate to `doHelperCall`, then move returned values from `r0`, `r1:r0`, or a stack vector-return slot into the IR temporary's selected virtual register. The code contains support for a special stack-layout path for `VECRET` followed by many `I32` arguments.

Hardware capability integration is important. `env->hwcaps` gates NEON selection, ARM architecture level checks for V8-only VFP operations such as `VRIntR` and `VMinMaxNum`, and the choice of 64-bit integer temporary representation. The same IR operation may lower to NEON, VFP, paired integer registers, or helper calls depending on these capabilities.

## Risks

The selector is intentionally partial: many unsupported IR shapes call `vpanic`. This is acceptable only if upstream ARM guest-to-IR generation and optimization never present those forms for this host configuration. Adding new IR ops or optimizer rewrites without extending this selector can create runtime translation failures.

There are several explicit limitations around immediates and addressing. VFP guest-state `Get`/`Put` paths note that offsets beyond the VFP addressing range or not divisible by four would require longer code. NEON and vector element operations often require constant lane indices or shift/fixed-conversion amounts and panic otherwise.

Helper-call marshalling is conservative and narrow. The fast path relies on `mightRequireFixedRegs`; the slow path handles only a small set of argument and return types; `GSPTR` and some vector-return paths contain assertions marked with `ATC`. Stack-argument support exists only for a very specific `VECRET` plus `I32` argument shape, with a fixed 256-byte stack frame.

Correctness is sensitive to fixed-register conventions. Several operations temporarily use real ARM registers for multiply, helper calls, exclusive loads/stores, and ABI returns. The selector relies on the register allocator and `ARMInstr_Call` metadata to understand which fixed registers are read or clobbered. Any new instruction pattern that uses fixed registers must preserve that accounting.

Floating-point selection mutates FPSCR for rounding-mode-sensitive conversions and then restores it. Missing a restore, introducing code between rounding-mode set and restore that assumes default FPSCR, or adding unsupported V8-only operations on older hosts would affect floating-point correctness.

## Test and Build Signals

Build-level signals should include compiling the VEX ARM host backend with this file and the ARM instruction definitions. The file has strong compile-time coupling to `host_arm_defs.h` constructors and enum values, so constructor signature changes or enum renames will fail at build time.

Runtime translation signals include exercising ARM-host VEX translations that cover scalar integer arithmetic, little-endian memory loads/stores, guest-state `Get`/`Put`, guarded loads/stores, dirty helper calls, conditional exits, direct and indirect block exits, LL/SC, memory fences, VFP F32/F64 arithmetic/conversions, and NEON vector operations on hosts with `VEX_HWCAPS_ARM_NEON`.

Debug signals are available through `VEX_TRACE_VCODE`, which causes `addInstr` and the statement/terminator selectors to print IR and selected ARM virtual instructions. Assertion and panic messages from `vassert`, `ppIRExpr`, `ppIRStmt`, and `vpanic` identify unsupported selector paths and invariant violations during translation.

Architecture-variant testing is especially important. The non-NEON path should validate paired-register `I64` handling, while the NEON path should validate `HRcFlt64` `I64` temporaries, vector loads/stores, and NEON arithmetic. ARMv8-capability tests should cover `RoundF32/F64toInt` and `MaxNum/MinNum`; pre-v8 tests should confirm those IR forms are not presented or fail predictably.

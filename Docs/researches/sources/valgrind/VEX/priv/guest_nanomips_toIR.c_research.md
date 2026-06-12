# Research: sources/valgrind/VEX/priv/guest_nanomips_toIR.c

## Purpose

This file translates nanoMIPS guest instructions into VEX IR. It implements the exported `disInstr_nanoMIPS` frontend entry point and a set of local decoders for nanoMIPS 16-bit, 32-bit, and 48-bit instruction encodings. The translator maps guest register and memory operations onto `VexGuestMIPS32State`, emits control-flow exits, updates the guest PC, and recognizes Valgrind special instruction preambles.

## Important APIs and Data Structures

- `disInstr_nanoMIPS(...)` is the public single-instruction translator declared in `guest_nanomips_defs.h`.
- `irsb` is a file-static pointer to the current IR superblock being populated.
- `guest_PC_curr_instr` stores the guest address of the instruction currently being decoded.
- `getUShort` and `getUInt` read nanoMIPS instruction bytes according to `_MIPSEL` or `_MIPSEB`.
- Register mapping arrays such as `GPR3_list`, `GPR4_list`, `GPR4_zero_list`, `GPR3_src_store_list`, `GPR2_reg1_list`, and `GPR2_reg2_list` implement compact-register encoding tables.
- IR builder helpers include `stmt`, `mkU8`, `mkU32`, `putPC`, `putIReg`, `getIReg`, LL/SC state accessors, `unop`, `binop`, `qop`, `newTemp`, `assign`, `store`, `load`, and `mkexpr`.
- Decoder functions are organized by instruction pool, for example `nano_plsu12`, `nano_p32a`, `nano_pu12`, `nano_pbr1`, `nano_pbr2`, `nano_pll`, `nano_psc`, `dis_nanoMIPS16`, `dis_nanoMIPS32`, and `dis_nanoMIPS48`.

## Control Flow

`disInstr_nanoMIPS` initializes a `DisResult`, records the current `IRSB` and PC in file-static variables, and points at `guest_code + delta`. It first calls `check_for_special_requests_nanoMIPS`, which recognizes Valgrind client-request, no-redirection, and IR-injection preambles. If no special request matches, it reads the first 16 bits, classifies the instruction length from the opcode, and dispatches to `dis_nanoMIPS16`, `dis_nanoMIPS32`, or `dis_nanoMIPS48`.

The length-specific decoders use nested switch statements and helper decoders for instruction pools. Most arithmetic and logical instructions emit direct `IRStmt_Put` writes to guest registers using VEX `Iop_*` operations. Loads and stores compute an address expression and emit endian-aware `IRExpr_Load` or `IRStmt_Store`. Branch and call instructions update `dres->whatNext`, `dres->jk_StopHere`, emit guarded exits when needed, and write a fall-through or target PC. After decoding, the exported entry point writes the sequential PC for normal continuation and selected stop reasons.

## Dependencies

- `libvex_ir.h` and `libvex.h` provide IR constructors, `IRSB`, `IRStmt`, `IRExpr`, `IROp`, `IRTemp`, and helper APIs such as `addStmtToIRSB`.
- `libvex_guest_mips32.h` defines `VexGuestMIPS32State` offsets used for integer registers, PC, load-linked state, client-request metadata, and no-redirection state.
- `main_util.h` and `main_globals.h` provide `vassert`, `vex_printf`, `vex_traceflags`, and tracing controls.
- `guest_generic_bb_to_IR.h` provides `DisResult`, `Dis_Continue`, `Dis_StopHere`, and jump-kind conventions.
- `guest_nanomips_defs.h` and `common_nanomips_defs.h` provide the frontend declaration and opcode constants.

## Integration Points

The generic VEX block translator calls `disInstr_nanoMIPS` for nanoMIPS guest code. The IR it emits references the MIPS32 guest-state layout described by `nanomipsGuest_layout` in `guest_nanomips_helpers.c`. Special instruction preamble handling integrates with Valgrind client requests, `guest_NRADDR`, no-redirection calls, and IR injection. The emitted jump kinds (`Ijk_Boring`, `Ijk_Call`, `Ijk_Ret`, `Ijk_Sys_syscall`, `Ijk_SigTRAP`, `Ijk_SigILL`, `Ijk_ClientReq`, `Ijk_NoRedir`, `Ijk_InvalICache`) control how the generic dispatcher terminates or continues translation.

## Risks

- The translator relies on many hand-coded bitfield extractions; incorrect shifts or sign extension can silently mis-translate individual opcodes.
- Endianness is compile-time selected and affects instruction fetches as well as load/store IR; misconfigured target macros can produce incorrect decoding.
- Unsupported instructions call `vex_printf` and `vassert(0)`, which is useful during development but harsh for broad binary coverage.
- The file uses file-static mutable state (`irsb`, `guest_PC_curr_instr`), so translation must remain single-instruction scoped and not reentrant.
- Register zero behavior is implemented in `putIReg` and `getIReg`; any direct guest-state write bypassing these helpers could corrupt architectural `r0` semantics.
- Branch PC updates are split between decoder-specific writes and the final sequential-PC write in `disInstr_nanoMIPS`, so new stop reasons need careful integration.

## Test and Build Signals

Useful build signals include compiling both `_MIPSEL` and `_MIPSEB` configurations and ensuring all opcode constants from `common_nanomips_defs.h` resolve. Runtime tests should decode representative 16-bit, 32-bit, and 48-bit instructions; arithmetic, shift, load/store, LL/SC, branch, call, return, syscall, break/trap, and special-request preamble cases; zero-register writes; sign-extension edge cases; and PC update behavior for continue and stop-here instructions. Trace output through `DIP` is a diagnostic signal when `VEX_TRACE_FE` is enabled.

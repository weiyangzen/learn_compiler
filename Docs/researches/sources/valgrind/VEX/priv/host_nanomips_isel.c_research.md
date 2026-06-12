# Research: sources/valgrind/VEX/priv/host_nanomips_isel.c

## Purpose

`host_nanomips_isel.c` is the VEX instruction selector for nanoMIPS as a host architecture. It translates an `IRSB` of VEX IR into a `HInstrArray` of `NANOMIPSInstr` pseudo-instructions, using the register and instruction constructors from `host_nanomips_defs.h`. The selector covers integer, memory, helper-call, atomic, and control-flow operations needed by the nanoMIPS backend.

## Important APIs/Data Structures

- `ISelEnv` carries the immutable IR type environment, IRTemp-to-virtual-register maps, host capabilities, chaining policy, `max_ga`, the output `HInstrArray`, and the virtual-register counter.
- `lookupIRTemp` and `lookupIRTemp64` read the precomputed mapping from IR temporaries to one 32-bit virtual register or a high/low pair for `Ity_I64`.
- `addInstr` appends a `NANOMIPSInstr` and optionally prints it under `VEX_TRACE_VCODE`.
- `newVRegI` allocates a new virtual `HRcInt32` register.
- `mk_iMOVds_RR` creates a register move using `NMalu_OR` with identical source operands.
- `extractConst` converts supported IR constants to sign-extended `Int` values.
- `doHelperCall` marshals dirty/CCall arguments into nanoMIPS ABI argument registers `$a0` through `$a7`, handles optional guards, computes a `RetLoc`, and emits `NANOMIPSInstr_Call`.
- `iselWordExpr_R` lowers `Ity_I1`, `Ity_I8`, `Ity_I16`, and `Ity_I32` expressions to one virtual GPR.
- `iselInt64Expr` lowers `Ity_I64` expressions to high/low 32-bit virtual GPR pairs.
- `iselStmt` lowers VEX statements such as stores, puts, temporary writes, dirty calls, LL/SC, CAS, and exits.
- `iselNext` lowers the block terminator into direct, indirect, or assisted exits.
- `iselSB_NANOMIPS` is the exported top-level selector.

## Control Flow

`iselSB_NANOMIPS` validates the host architecture and endianness, initializes an `ISelEnv`, allocates one or two virtual registers for each IRTemp depending on type, emits the mandatory event check, optionally emits a profile increment, lowers every IR statement through `iselStmt`, lowers the final `next` and jump kind through `iselNext`, records `n_vregs`, and returns the populated instruction array.

Expression lowering is recursive. Word expressions handle reads, loads, guest-state gets, integer binops, comparisons, selected widening/narrowing/unary operations, `Rotx32`, conditional expressions via `movn`, constants, and simple `CCall`s. Supported 64-bit expressions are represented as high/low pairs and include loads, guest-state gets, div/mod pairs, signed/unsigned widening multiply, little-endian `Shr64`, `32HLto64`, `Or64`, and `1Sto64`.

Statement lowering evaluates address/data expressions, emits host pseudo-instructions, and returns once a case is handled. 8/16/32-bit stores and puts become single memory operations; 64-bit values become two word operations. `Ist_WrTmp` copies selected expression results into preassigned temp registers. Dirty calls delegate argument and return handling to `doHelperCall`. `Ist_LLSC` maps to load-linked or store-conditional pseudo-instructions. `Ist_CAS` maps to 32-bit or 64-bit CAS pseudo-instructions. Exit statements and block terminators choose `XDirect` when chaining to a known destination is allowed, `XIndir` for dynamic boring/call/return destinations when chaining is allowed, and `XAssisted` for non-boring or no-chaining transfers.

## Dependencies

- `libvex_basictypes.h`, `libvex_ir.h`, and `libvex.h` provide IR types, expressions, statements, operations, jump kinds, and ABI return-location helpers.
- `main_util.h` and `main_globals.h` provide allocation, assertions, panics, tracing flags, and printing helpers.
- `host_generic_regs.h` provides `HReg`, virtual-register construction, and `HInstrArray`.
- `host_nanomips_defs.h` supplies register aliases, the helper-call register count, and all `NANOMIPSInstr_*` constructors used by the selector.

## Integration Points

The generic VEX host pipeline calls `iselSB_NANOMIPS` after frontend translation has produced an `IRSB`. The returned `HInstrArray` is consumed by the generic register allocator and then by `emit_NANOMIPSInstr` in `host_nanomips_defs.c`. Helper calls integrate with VEX dirty helpers and C calls through `IRCallee`, `IRDirty`, and `RetLoc`. Guest-state memory operations assume `GuestStatePointer` points at the active guest state and that guest offsets fit the backend's short memory form. Control-flow lowering integrates with dispatcher chaining policy, event checks, profile increments, and `max_ga` fast-entry selection for forward direct exits.

## Risks

- The selector is intentionally incomplete: unsupported IR operations print the failing op/expression/statement and panic. Broad guest coverage depends on the frontend only emitting supported integer IR.
- `Iop_Shr64` has an implementation only under `_MIPSEL`; the `_MIPSEB` branch asserts unconditionally.
- All selected host registers are 32-bit (`HRcInt32`), and 64-bit IR values rely on high/low pairing. Endianness assumptions in 64-bit loads, stores, CAS, and helper returns must stay aligned with the guest and host conventions.
- Guest-state and memory offsets are asserted to fit within 12-bit ranges in many paths; larger offsets require additional address materialization that this selector does not generate.
- Helper-call argument marshalling has a fast/slow split based on whether argument evaluation might need fixed registers. The slow-path loop nests a second loop inside the argument loop, which can repeatedly move already-seen arguments and should be reviewed before extending call support.
- `Iex_Qop` `Rotx32` builds its immediate as `(src3 << 6) | (src4 << 6) | src2`, so `src3` and `src4` occupy the same bit position; that may be intentional for the encoded operation or a bit-packing defect.
- Conditional exits depend on guard values being materialized as 0/1 word registers that match the emitter's branch-over-exit convention.

## Test/Build Signals

Build signals include compiling `iselSB_NANOMIPS` with all referenced IR operation names and backend constructors available. Selector tests should feed synthetic `IRSB`s covering integer binops, compares, casts, constants, loads/gets, stores/puts, 64-bit high/low operations, dirty calls with guarded and unguarded returns, `CCall`, LL/SC, 32-bit and 64-bit CAS, direct exits, indirect exits, assisted exits, profile increments, and both chaining modes. End-to-end signals include successful register allocation of the produced `HInstrArray`, successful emission by `emit_NANOMIPSInstr`, stable event-check placement as the first instruction, and VEX trace output under `VEX_TRACE_VCODE` for debugging failed reductions.

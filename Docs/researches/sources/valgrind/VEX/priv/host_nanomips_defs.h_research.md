# Research: sources/valgrind/VEX/priv/host_nanomips_defs.h

## Purpose

`host_nanomips_defs.h` is the private interface for VEX's nanoMIPS host backend. It defines the host register model, the `NANOMIPSInstr` pseudo-instruction representation, operation enums, and the exported hooks used by instruction selection, register allocation, assembly emission, translation chaining, profile-counter patching, and real-register universe construction.

## Important APIs/Data Structures

- Inline register constructors `hregNANOMIPS_GPR0` through selected allocatable/non-allocatable GPRs create `HReg` values with `HRcInt32` class, physical encodings, and universe indices.
- Register aliases define backend conventions: `GuestStatePointer` is GPR23, `StackFramePointer` is GPR30, `StackPointer` is GPR29, and `Zero` is GPR0.
- `NANOMIPS_N_REGPARMS` sets the helper-call ABI limit to eight integer argument registers, corresponding to `$a0` through `$a7`.
- `NANOMIPSInstrTag` enumerates the backend instruction variants: immediate, unary, ALU, compare, call, translation exits (`XDirect`, `XIndir`, `XAssisted`), event/profile checks, memory operations, CAS, LL/SC, and conditional move.
- Operation enums `NANOMIPSImmOp`, `NANOMIPSUnaryOp`, `NANOMIPSAluOp`, `NANOMIPSCondCode`, and `NANOMIPSMoveCondOp` describe selector-facing operations before final bit encoding.
- `NANOMIPSInstr` is a tagged union whose arms hold operands for every pseudo-instruction kind, including guest-PC store address/offset fields for exits and full old/expected/data register sets for 32-bit and 64-bit CAS.
- Constructor declarations such as `NANOMIPSInstr_Imm`, `NANOMIPSInstr_Alu`, `NANOMIPSInstr_XDirect`, `NANOMIPSInstr_Cas`, and `NANOMIPSInstr_MoveCond` are the creation API used by `host_nanomips_isel.c`.
- Backend service declarations include pretty-printing, register usage/remapping, spill/reload generation, move generation, `iselSB_NANOMIPS`, `emit_NANOMIPSInstr`, `evCheckSzB_NANOMIPS`, chaining patch hooks, profile patching, and `getRRegUniverse_NANOMIPS`.

## Control Flow

This header has no runtime control flow. Its compile-time control role is to keep the instruction selector, allocator interface, emitter, dispatcher patching code, and generic VEX backend hooks in sync around one `NANOMIPSInstr` contract.

## Dependencies

- `libvex_basictypes.h` supplies fixed-width VEX scalar types.
- `libvex.h` supplies architecture, ABI, invalidation range, return-location, and jump-kind types used in backend hooks.
- `host_generic_regs.h` supplies `HReg`, register classes, usage/remap structures, and `HInstrArray`-related backend types.
- `common_nanomips_defs.h` supplies nanoMIPS opcode/pool constants used by the implementation side.

## Integration Points

`host_nanomips_isel.c` consumes this header to construct nanoMIPS host instructions from VEX IR. `host_nanomips_defs.c` implements the declared constructors, allocator callbacks, emitter, chaining patch functions, and register universe. The generic VEX host backend integrates through `iselSB_NANOMIPS`, `emit_NANOMIPSInstr`, spill/reload/move helpers, and translation-chaining/profile patch hooks. The register aliases also define the contract with the guest-state pointer and dispatcher calling convention.

## Risks

- The header aliases `StackFramePointer` to `hregNANOMIPS_GPR30()`, but this file does not define a `hregNANOMIPS_GPR30` constructor; users must rely on some other definition or hit a compile-time failure when that alias is used.
- The backend is explicitly 32-bit-register oriented (`HRcInt32`), while some APIs carry `mode64` parameters for the generic interface; implementation users must not assume 64-bit host support.
- Adding a new instruction tag requires synchronized updates in constructors, pretty-printing, register usage, remapping, emission, and possibly spilling or chaining logic.
- Memory operand comments say some sizes are "for now" limited, but constructors admit byte, halfword, and word loads/stores; semantic expectations must be checked in the emitter.
- Translation-exit structures combine guest PC writes, conditions, and dispatcher calls; incorrect field ordering or condition handling can break chaining and block exits.

## Test/Build Signals

Build signals include successful compilation of both `host_nanomips_defs.c` and `host_nanomips_isel.c` against this header, with no missing register constructor or enum-case errors. Behavioral signals should exercise every `NANOMIPSInstrTag` through register allocation and emission, helper calls with all eight argument registers, spill/reload generation, CAS and LL/SC forms, conditional exits, direct and indirect chaining, profile-counter patching, and event-check sizing.

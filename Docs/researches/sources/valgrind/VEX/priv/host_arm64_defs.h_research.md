# Research: sources/valgrind/VEX/priv/host_arm64_defs.h

## Purpose

`host_arm64_defs.h` is the private ARM64 host backend interface for VEX. It defines the host-side register universe subset, ARM64 operand forms, operation enums, and the `ARM64Instr` intermediate instruction representation consumed by register allocation and final instruction emission.

The file is also the public contract between ARM64 instruction selection, register allocation, spill/reload generation, machine-code emission, event-check/chaining patching, and profiling-counter patching.

## Important APIs and Data Structures

- Physical-register constructors: `hregARM64_X0` through selected integer registers, `hregARM64_Q16` through `Q20`, `hregARM64_D8` through `D13`, `hregARM64_X21`, and `hregARM64_XZR_XSP`.
- `ARM64_N_ARGREGS`: declares the eight integer argument registers `x0` through `x7`.
- `ARM64CondCode`: encodes ARM64 condition codes from `EQ` through `NV`.
- Operand forms:
  - `ARM64AMode`: memory addressing as `RI9`, scaled `RI12`, or register-plus-register `RR`.
  - `ARM64RIA`: arithmetic operand as register or 12-bit immediate with optional left shift by 12.
  - `ARM64RIL`: logical operand as register or ARM64 logical-immediate bitfield encoding.
  - `ARM64RI6`: shift count as register or immediate 1..63.
- Operation enums cover integer logic, shifts, register-with-shift arithmetic, unary ops, multiply variants, integer/FP conversions, scalar FP ops, vector binary/modify/unary/narrow/shift ops, and instruction tags.
- `ARM64Instr`: tagged union for all ARM64 host pseudo-instructions and real-instruction abstractions used by the backend.
- Constructor APIs: `ARM64Instr_*`, `ARM64AMode_*`, `ARM64RIA_*`, `ARM64RIL_*`, and `ARM64RI6_*`.
- Backend hooks: `getRegUsage_ARM64Instr`, `mapRegs_ARM64Instr`, `emit_ARM64Instr`, `genSpill_ARM64`, `genReload_ARM64`, `genMove_ARM64`, `getRRegUniverse_ARM64`, and `iselSB_ARM64`.
- Runtime patch hooks: `evCheckSzB_ARM64`, `chainXDirect_ARM64`, `unchainXDirect_ARM64`, and `patchProfInc_ARM64`.

## Control Flow

This header has no executable control flow, but it defines the data flow through the ARM64 host backend. Instruction selection creates `ARM64Instr` nodes with operands described by the operand structs. Register allocation then queries and rewrites those nodes through `getRegUsage_ARM64Instr` and `mapRegs_ARM64Instr`. Spill/reload and move generation use the same instruction model, and final emission lowers each `ARM64Instr` to bytes through `emit_ARM64Instr`.

Control-transfer instruction tags model VEX exits: `XDirect` for known guest-address transfers, `XIndir` for register-valued transfers, and `XAssisted` for dispatcher-assisted exits. `EvCheck` and `ProfInc` are pseudo-instructions that are patched or interpreted by later backend stages.

## Dependencies

- Includes `libvex_basictypes.h` for VEX scalar types.
- Includes `libvex.h` for architecture, ABI, endianness, invalidation range, and host-info types.
- Includes `host_generic_regs.h` for `HReg`, `HRegUsage`, `HRegRemap`, `HInstr`, `HInstrArray`, and register classes.
- Uses VEX IR-facing types such as `IRSB`, `IRJumpKind`, `RetLoc`, and architecture-info structures via declarations in included headers.

## Integration Points

- `host_arm64_isel.c` builds `ARM64Instr` trees and relies on this header's register and operand constructors.
- The ARM64 register allocator depends on exact register-use descriptions for calls, fixed-register atomics, vector operations, event checks, and pseudo-instructions.
- The ARM64 assembler/emitter consumes the instruction tags and operand encodings to produce machine code.
- Chaining and profiling patchers use the instruction shapes emitted for `XDirect`, `EvCheck`, and `ProfInc`.
- The special `X21` baseblock register is exposed here and used by selector-generated guest-state accesses.

## Risks

- `hregARM64_XZR_XSP` is register encoding 31 and can mean either zero register or stack pointer depending on instruction position. Misusing it can silently generate wrong code.
- Operand range invariants are encoded in comments and constructors: `RI9` is signed 9-bit, `RI12` is scaled by access size, `RI6` excludes zero, and logical immediates require ARM64's bitfield encoding.
- `ARM64Instr` is size-sensitive; the selector asserts it stays within a small size budget. Adding fields to union variants can increase memory pressure or trip assertions.
- Fixed-register pseudo-instructions for calls, atomics, and CAS/CASP depend on exact register conventions documented in the struct comments.
- Vector and scalar FP values share `HRcFlt64` and `HRcVec128` abstractions; mismatched constructor choice can break allocator class assumptions.
- New instruction tags require synchronized updates across constructors, pretty printing, register usage, register mapping, emission, move/spill support if relevant, and tests.

## Test and Build Signals

- A successful VEX ARM64 host build validates that instruction constructors, enum tags, and backend hook declarations match their implementations.
- Register-allocation stress tests should exercise calls, spills/reloads, vector ops, atomics, CAS/CASP, and pseudo-instructions with fixed registers.
- Emission tests or runtime translations should cover each operand family: scaled and unscaled memory addresses, logical immediates, shifted-register arithmetic, scalar FP, vector narrowing/shifts, event checks, and exits.
- Chaining tests should verify `chainXDirect_ARM64` and `unchainXDirect_ARM64` patch direct exits correctly.
- Profiling-counter tests should verify `patchProfInc_ARM64` can patch `ProfInc` sites emitted before the final counter address is known.

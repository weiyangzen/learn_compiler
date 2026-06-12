# Research: sources/valgrind/VEX/priv/host_mips_defs.h

## Purpose

`host_mips_defs.h` is the public MIPS backend interface for VEX host instruction selection, register allocation, pretty-printing, assembly emission, block chaining, and profiling patching. It defines the MIPS host register namespace, instruction data model, operand/address helper types, operation enums, and the external functions implemented by the backend.

The header is architecture-specific glue between generic VEX host machinery and MIPS32/MIPS64 machine-code generation. It describes host instructions at a level above binary encoding while still preserving MIPS-specific constraints such as 16-bit immediates, HI/LO registers, FCSR/MSA control state, branch chaining templates, and 32-bit versus 64-bit register classes.

## Important APIs and Data Structures

- Register constructors: the inline `hregMIPS_*()` helpers build real `HReg` values for allocatable GPRs, FPRs, MSA vector registers, fake 32-bit double registers, HI/LO, zero, stack, argument, return, and guest-state pointer registers. `GuestStatePointer()`, `StackFramePointer()`, `StackPointer()`, and `Zero()` name key fixed registers.
- Guest-state offsets and ABI constants: `COND_OFFSET()`, `MSACSR_OFFSET()`, and `MIPS_N_REGPARMS` encode mode- and target-dependent backend assumptions used by generated code and helper-call setup.
- `MIPSCondCode` enumerates integer condition codes used by comparisons, conditional calls, and block exits. `showMIPSCondCode()` exposes text formatting.
- `MIPSAMode` represents memory addressing as either immediate plus base register (`Mam_IR`) or register plus register (`Mam_RR`). Constructors and helpers include `MIPSAMode_IR()`, `MIPSAMode_RR()`, `dopyMIPSAMode()`, `nextMIPSAModeFloat()`, `nextMIPSAModeInt()`, and `ppMIPSAMode()`.
- `MIPSRH` represents an ALU/shift right operand as either a signed/unsigned 16-bit immediate or a register. Its constructors are `MIPSRH_Imm()` and `MIPSRH_Reg()`.
- Operation enums cover integer unary, ALU, shifts, multiply-accumulate, FP operations, FP/GPR moves, conditional moves, bit-rotation helpers, and MSA groups (`MSAMI10Op`, `MSAELMOp`, `MSA2ROp`, `MSA2RFOp`, `MSA3ROp`, `MSA3RFOp`, `MSAVECOp`, `MSABITOp`, `MSADF`, and related data-format masks).
- `MIPSInstrTag` names every instruction family handled by the backend, including integer operations, loads/stores, LL/SC/CAS, calls, block exits, event checks, profile increments, FP operations, FCSR moves, MSA vector operations, and fake instructions expanded during emission.
- `MIPSInstr` is the central tagged union. Each union arm stores exactly the operands needed by one instruction family, for example `Alu`, `Shft`, `Call`, `XDirect`, `Load`, `Cas`, `FpTernary`, `EvCheck`, `Msa3R`, or `MsaBit`.
- Public constructors such as `MIPSInstr_LI()`, `MIPSInstr_Alu()`, `MIPSInstr_Load()`, `MIPSInstr_Call()`, `MIPSInstr_XDirect()`, `MIPSInstr_FpBinary()`, and `MIPSInstr_Msa3R()` allocate and initialize `MIPSInstr` objects.
- Backend service APIs include `ppMIPSInstr()`, `getRegUsage_MIPSInstr()`, `mapRegs_MIPSInstr()`, `emit_MIPSInstr()`, `genSpill_MIPS()`, `genReload_MIPS()`, `genMove_MIPS()`, `getRRegUniverse_MIPS()`, `iselSB_MIPS()`, `evCheckSzB_MIPS()`, `chainXDirect_MIPS()`, `unchainXDirect_MIPS()`, and `patchProfInc_MIPS()`.

## Control Flow

Clients of the header generally build VEX host instructions through the `MIPSInstr_*` constructors rather than filling `MIPSInstr` unions directly. Instruction selection creates these objects from IR; register allocation queries `getRegUsage_MIPSInstr()` and rewrites operands through `mapRegs_MIPSInstr()`; spilling and reloading use `genSpill_MIPS()` and `genReload_MIPS()`; final code generation calls `emit_MIPSInstr()`.

Register setup starts with mode-sensitive inline constructors. The same symbolic helper can produce an `HRcInt32` or `HRcInt64` GPR, `HRcFlt32` or `HRcFlt64` FP register, or `HRcVec128` vector register depending on `mode64`. Fake `D0` through `D7` double registers are asserted to exist only in 32-bit mode.

Instruction control flow is tag-driven. A `MIPSInstrTag` selects a matching `MIPSInstr.Min.*` union arm, and every downstream backend pass must switch on the same tag set. This contract is broad: adding or changing a tag requires constructor, pretty-printer, register-usage, register-remap, and emission support.

Block-exit tags (`Min_XDirect`, `Min_XIndir`, `Min_XAssisted`) carry guest PC address modes plus conditional metadata. The direct case also records whether the dispatcher should chain to a fast or slow entry point. Profiling and event-check tags represent code templates whose size and patchability are part of the backend ABI.

## Dependencies

The header includes `libvex_basictypes.h`, `libvex.h`, and `host_generic_regs.h`. It relies on VEX basic types (`Bool`, `UInt`, `UChar`, `Addr64`, `HChar`), architecture enums (`VexArch`, `VexEndness`, `IRJumpKind`), register allocator types (`HReg`, `HRegUsage`, `HRegRemap`, `RRegUniverse`, `HInstr`, `HInstrArray`), IR block types (`IRSB`), and dispatch/patching support types such as `VexInvalRange`.

Several declarations are coupled to compile-time target macros. `MIPS_N_REGPARMS` depends on `VGP_mips32_linux`, and many FP operations have MIPS ISA revision-specific behavior in the implementation. The header also assumes VEX allocation and assertion helpers through the implementation contract.

## Integration Points

`iselSB_MIPS()` is the entry point from VEX IR instruction selection into this backend. It consumes guest/host architecture metadata, ABI information, and host extension flags, and produces an `HInstrArray` of MIPS host instructions.

The generic register allocator integrates through `getRRegUniverse_MIPS()`, `getRegUsage_MIPSInstr()`, `mapRegs_MIPSInstr()`, `genSpill_MIPS()`, `genReload_MIPS()`, and `genMove_MIPS()`. The contract depends on the `HReg` indexes defined by the inline register helpers being stable and matching the implementation's register universe.

The dispatcher and translation cache integrate through `emit_MIPSInstr()`, `evCheckSzB_MIPS()`, `chainXDirect_MIPS()`, `unchainXDirect_MIPS()`, and `patchProfInc_MIPS()`. These APIs expose exact generated-code shapes that later patching code must recognize.

Debugging and disassembly paths integrate through `ppHRegMIPS()`, `ppMIPSAMode()`, `ppMIPSRH()`, `ppMIPSInstr()`, and the many `show*()` functions for op names and MSA data formats.

## Risks

The register definitions are highly positional. The allocatable/non-allocatable split, physical encodings, and virtual-register indexes must stay consistent with `getRRegUniverse_MIPS()` and emitter encoding helpers. A mismatch can produce incorrect allocation, wrong machine code, or broken pretty-print output.

Mode-sensitive register classes are fragile. Several helpers assert specific `mode64` values, especially fake 32-bit double registers and 64-bit-only bit-extract behavior. Passing the wrong class or mode can trip assertions or produce invalid opcodes.

Instruction tags require complete backend coverage. Adding an enum or union arm without updating construction, printing, reg-use, remapping, spill/reload interactions if needed, and emission will fail late through `vpanic()` or generate invalid code.

Immediate constraints are semantic, not just structural. Comments on ALU and shift instructions document signedness and width restrictions such as `Malu_SUB` not accepting immediate `-32768`; callers must respect these constraints before emission.

Patchable code templates are part of an implicit binary ABI. The `XDirect`, `EvCheck`, and `ProfInc` layouts declared here must remain coordinated with the implementation and dispatcher patching code.

## Test/Build Signals

Primary build signals are successful compilation of the MIPS host backend in both MIPS32 and MIPS64 configurations, with ISA revision conditionals exercised where supported. Header-level breakage often appears as constructor prototype mismatches, missing enum cases, or invalid `HReg` class use in backend implementation files.

Runtime signals include register allocator sanity checks succeeding for both modes, instruction selection producing only supported tags, no `vassert()` or `vpanic()` during pretty-printing or emission, correct LL/SC/CAS behavior, correct FP/MSA register class handling, and successful dispatcher chaining, unchaining, event-check, and profile-counter patching paths.


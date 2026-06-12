# Research: sources/valgrind/VEX/priv/host_arm_defs.h

## Purpose

`host_arm_defs.h` is the public internal contract for VEX's 32-bit ARM host backend. It declares ARM real-register helpers, condition-code enums, operand/addressing-mode structures, VFP and NEON operation enums, the tagged `ARMInstr` instruction representation, instruction constructors, pretty-printers, register-allocation hooks, emission hooks, spill/reload helpers, instruction selection, event-check sizing, and patching entry points.

The header is not just a declaration list; it defines the backend's instruction vocabulary and data layout. Producers such as instruction selection use these types and constructors, while consumers such as register allocation and code emission rely on the tags and union fields staying synchronized with the implementation.

## Important APIs/Data Structures

- Register helpers `hregARM_R*`, `hregARM_D*`, `hregARM_S*`, and `hregARM_Q*` create `HReg` descriptors with fixed encodings and allocator indices. `ARM_N_ARGREGS` defines four integer argument registers, `r0`-`r3`.
- `ARMCondCode` models ARM condition encodings from `EQ` through `NV`, with `showARMCondCode` declared for text output.
- Addressing mode structures:
  - `ARMAMode1` for word/byte load-store forms, either register plus signed 12-bit immediate range or base plus shifted index.
  - `ARMAMode2` for halfword/signed-byte forms, either register plus signed 8-bit immediate range or base plus index.
  - `ARMAModeV` for VFP offsets, requiring signed word-multiple offsets in the `-1020..1020` range.
  - `ARMAModeN` for NEON memory operands with optional update/index register.
- Operand structures include `ARMRI84` for ARM shifter operands, `ARMRI5` for shift counts, `ARMNImm` for NEON immediates, and `ARMNRS` for NEON register-or-scalar operands.
- Operation enums cover integer ALU, shifts, unary operations, multiplies, VFP binary/unary operations, NEON binary/shift/unary/scalar/dual operations, and their name/data-type printers.
- `ARMInstrTag` and `ARMInstr` define the instruction IR. The union covers baseline ARM instructions, exits/calls, exclusive load/store helpers, VFP instructions, FPSCR/fence/CLREX operations, NEON loads/stores and arithmetic, synthetic `Add32`, event checks, and profiling increments.
- Backend hooks include `getRegUsage_ARMInstr`, `mapRegs_ARMInstr`, `emit_ARMInstr`, `genSpill_ARM`, `genReload_ARM`, `genMove_ARM`, `getRRegUniverse_ARM`, `iselSB_ARM`, `evCheckSzB_ARM`, `chainXDirect_ARM`, `unchainXDirect_ARM`, and `patchProfInc_ARM`.

## Control Flow

The header establishes a pipeline contract. Instruction selection creates `ARMInstr` objects using the declared constructors and may also create address modes and operands. The register allocator queries `getRRegUniverse_ARM`, uses `getRegUsage_ARMInstr` to discover read/write sets, rewrites registers with `mapRegs_ARMInstr`, and asks `genSpill_ARM`, `genReload_ARM`, or `genMove_ARM` for auxiliary instructions. The emitter serializes final instructions with `emit_ARMInstr`; later runtime systems can patch direct exits or profiling counters through the declared patching functions.

Within `ARMInstr`, control flow is tag-driven. Each `ARMInstrTag` selects the valid union member. Baseline tags handle integer arithmetic, memory, conditionals, calls, and exits; VFP tags handle scalar floating-point operations and register transfers; NEON tags handle vector memory and data processing; synthetic tags model backend-only sequences such as 128-bit spill/reload support, event checks, and profile increments.

## Dependencies

This header depends on `libvex_basictypes.h`, `libvex.h`, and `host_generic_regs.h` for VEX scalar types, architecture metadata, `HReg`, `HInstr`, `HInstrArray`, `HRegUsage`, `HRegRemap`, `RetLoc`, `IRSB`, `VexArchInfo`, `VexAbiInfo`, `VexInvalRange`, and related backend interfaces.

It is also tightly coupled to the ARM implementation file. Every enum tag and union member declared here must be handled coherently by constructors, pretty-printers, register-usage mapping, remapping, spill/reload generation where relevant, and emission.

## Integration Points

- Instruction selection integrates through `iselSB_ARM` and the large family of `ARMInstr_*` and operand constructors.
- Generic register allocation integrates through the real-register universe and the allocation helper callbacks.
- Generic host-code emission integrates through `emit_ARMInstr`.
- Dispatcher chaining integrates through `chainXDirect_ARM` and `unchainXDirect_ARM`.
- Profiling integrates through `ARMInstr_ProfInc` and `patchProfInc_ARM`.
- Diagnostics and trace output integrate through the `show*` helpers and `ppARMInstr`.

## Risks

- The header exposes some forms that are not necessarily supported everywhere in the implementation. In particular, register-index address modes exist in the type system for `ARMAMode1` and `ARMAMode2`, but implementation support is incomplete in key register-usage/remap/emission paths.
- The `ARMInstr` union is large and manually synchronized. Adding a tag requires coordinated updates across constructors, pretty-printing, register usage, remapping, emission, and any spill/move conventions.
- Several instruction comments encode ABI and backend conventions, such as hardwired multiply/exclusive-access registers and `r8` as guest-state pointer. Producers must honor those conventions because the allocator cannot express all architectural constraints directly.
- Conditional moves and conditional vector moves assert that the condition is not `ARMcc_AL`; memory constructors reject `ARMcc_NV`. Misusing these APIs will be caught by assertions rather than type checks.
- NEON data sizes and scalar indices are represented as plain `UInt` values, so legality is enforced by constructors/emitter assertions and switch cases rather than by stronger types.

## Test/Build Signals

The first build signal is declaration/definition consistency with `host_arm_defs.c` and any ARM instruction selector that includes this header. Changes to enum values, constructor signatures, or union fields should fail compilation in dependent code if not updated consistently.

Runtime test signals come from the implementation's assertions and pretty-printer/emitter coverage. A useful validation set should instantiate every public constructor used by instruction selection, run register-usage and remap passes over the resulting instructions, pretty-print them, and emit them where supported. Special attention should go to conditional instruction forms, direct exits, event checks, profiling increments, VFP/NEON spill and reload, and unsupported-but-declared address mode variants.

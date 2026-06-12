# Research: sources/valgrind/VEX/priv/host_s390_defs.h

## Purpose

`host_s390_defs.h` is the public private-backend contract for VEX's S/390 host code generator. It defines the S/390-specific host register helpers, memory addressing-mode representation, virtual instruction taxonomy, instruction payload structure, constructor prototypes, printing hooks, register-allocation hooks, emitter hooks, translation-chaining patch hooks, and host hardware-capability convenience macros used by the S/390 instruction selector and later backend stages.

The file does not implement selection or emission itself. Its main role is to keep all backend phases aligned on the same representation of S/390 pseudo-instructions before final machine-code emission.

## Important APIs/Data Structures

- Register helpers:
  - `s390_hreg_as_string`, `s390_hreg_gpr`, `s390_hreg_fpr`, and `s390_hreg_vr` construct or print S/390 host registers.
  - `s390_hreg_guest_state_pointer` and `s390_hreg_stack_pointer` expose dedicated backend registers.
  - `s390_gprno_from_arg_index` maps helper-call argument indexes to ABI argument GPR numbers, starting at r2.

- Address modes:
  - `s390_amode_t` distinguishes `B12`, `B20`, `BX12`, and `BX20` forms.
  - `s390_amode` stores the addressing tag, base register, optional index register, and displacement.
  - Constructors include `s390_amode_b12`, `s390_amode_b20`, `s390_amode_bx12`, `s390_amode_bx20`, `s390_amode_for_guest_state`, and `s390_amode_for_stack_pointer`.
  - `s390_amode_is_sane` and `s390_amode_as_string` support validation and diagnostics.

- Right-hand operands:
  - `s390_opnd_t` and `s390_opnd_RMI` encode the common register/memory/immediate operand choice used by arithmetic, tests, comparisons, moves, and vector helper forms.

- Instruction taxonomy:
  - `s390_insn_tag` covers scalar load/store/move/memcpy, integer ALU and multiply/divide forms, compare/test/condition conversion, helper calls, CAS/CDAS, BFP/DFP conversions and arithmetic, fences, memory immediates/adds, FPC rounding updates, translation chaining, event checks, profiling increments, and vector operations.
  - Operation enums refine instruction payloads: `s390_alu_t`, `s390_alu3_t`, `s390_unop_t`, `s390_bfp_*`, `s390_dfp_*`, `s390_fp_conv_t`, and vector operation enums.

- Instruction payloads:
  - `s390_insn` is the central pseudo-instruction union. The top-level `tag` selects the active `variant`, and `size` usually records result or operand width.
  - Large or uncommon payloads are factored into allocated detail records such as `s390_cdas`, `s390_dfp_binop`, `s390_fp_convert`, and `s390_helper_call` to keep the main instruction object smaller.
  - 128-bit floating/decimal values are represented explicitly as high and low FPRs. Comments specify that `_hi` is the lower-numbered register used in instruction encoding and carries the higher-significance bytes of a 128-bit value.

- Constructor APIs:
  - `s390_insn_*` constructors build every supported pseudo-instruction form, including 128-bit BFP/DFP variants, PFPO-style BFP/DFP conversion forms, translation-chaining forms, vector operations, and FPC rounding-mode updates.

- VEX backend hooks:
  - `ppS390AMode`, `ppS390Instr`, `ppHRegS390` provide pretty-printing.
  - `getRegUsage_S390Instr`, `mapRegs_S390Instr`, `getRRegUniverse_S390`, `genSpill_S390`, `genReload_S390`, `directReload_S390`, and `genMove_S390` form the register-allocation interface.
  - `emit_S390Instr` is the final emission entry point.
  - `iselSB_S390` is the instruction-selector entry point exported by the S/390 backend.
  - `evCheckSzB_S390`, `chainXDirect_S390`, `unchainXDirect_S390`, and `patchProfInc_S390` support dispatcher integration, code patching, and profiling.

- Hardware capability state:
  - `s390_host_hwcaps` stores installed facilities.
  - `s390_host_has_vx`, `s390_host_has_msa5`, `s390_host_has_mi2`, `s390_host_has_lsc2`, `s390_host_has_vxe`, `s390_host_has_nnpa`, `s390_host_has_dflt`, `s390_host_has_vxe2`, `s390_host_has_vxd`, `s390_host_has_msa8`, `s390_host_has_msa9`, `s390_host_has_mi3`, `s390_host_has_vxe3`, and `s390_host_has_msa12` test individual `VEX_HWCAPS_S390X_*` flags.

## Control Flow

This header defines data flow between backend stages rather than executable control flow. The implied pipeline is:

1. `iselSB_S390` lowers an `IRSB` to an `HInstrArray` of `s390_insn` pseudo-instructions.
2. The register allocator asks `getRegUsage_S390Instr` which registers each `s390_insn` reads or writes, uses `mapRegs_S390Instr` to rewrite virtual registers to assigned real registers, and uses spill/reload/move helpers for allocation pressure.
3. `emit_S390Instr` serializes each mapped `s390_insn` to host machine code.
4. Runtime patch helpers adjust emitted code for direct chaining and profiling.

The central invariant is that every producer and consumer interprets `s390_insn_tag`, operation-specific enums, and the `s390_insn.variant` union identically.

## Dependencies

- `libvex_basictypes.h` supplies base types such as `Bool`, `UChar`, `UInt`, `ULong`, and `HChar`.
- `libvex.h` supplies VEX-facing types such as `VexArchInfo`, `VexEndness`, `VexInvalRange`, `VexAbiInfo`, `IRSB`, `IRJumpKind`, and `RetLoc`.
- `host_generic_regs.h` supplies `HReg`, `HInstr`, `HInstrArray`, register-allocation usage/remap types, and register universe types.
- `s390_defs.h` supplies S/390 condition-code and rounding-mode types such as `s390_cc_t`, `s390_bfp_round_t`, and `s390_dfp_round_t`.
- The hardware capability macros depend on `VEX_HWCAPS_S390X_*` definitions visible through included VEX headers.

## Integration Points

- `host_s390_isel.c` consumes most of this file directly: it creates `s390_amode` values, emits `s390_insn_*` constructors, relies on the ABI register helper, tests hardware capabilities, and returns `HInstrArray *` through `iselSB_S390`.
- The implementation file that defines instruction constructors and emitters must match all enum values and union layouts in this header.
- Register allocation depends on exact read/write modeling for each union variant, including fixed real-register conventions documented in the payload comments.
- Translation chaining and profiling integrate with the dispatcher through `XDirect`, `XIndir`, `XAssisted`, `EvCheck`, `ProfInc`, and the patching APIs.
- Vector, BFP, DFP, and PFPO-style conversion support is gated by both instruction-selector choices and the hardware-capability macros declared here.

## Risks

- The `s390_insn` union is large and manually synchronized with many constructor, printer, register-use, mapper, and emitter paths. Adding a tag or enum value without updating all consumers can compile but fail at selection, allocation, printing, or emission time.
- Some enum ordering is semantically significant. The vector binop enum explicitly notes that the selector depends on the order of shift bit/byte variants.
- 128-bit FPR pair conventions are easy to misuse. The `_hi` member is both the higher-significance half and the lower-numbered register for encoding; confusing that convention can silently corrupt 128-bit values.
- Several instructions have implicit fixed-register constraints or clobbers represented in payload comments and detail structs. These constraints must be reflected accurately in register usage and emission.
- Hardware capability macros read global `s390_host_hwcaps`; using them before initialization or without matching selector/emitter gating can emit unsupported instructions.
- Address-mode displacement constraints are encoded structurally rather than by the C type system. Callers must use sanity checks and the right constructor for opcode-specific displacement restrictions.

## Test/Build Signals

- A successful S/390 VEX build should compile all consumers of this header without missing switch cases, incompatible constructor signatures, or unknown enum values.
- Backend self-tests should exercise representative integer, BFP, DFP, vector, CAS/CDAS, helper-call, event-check, and translation-chaining instructions so register-use and emitter paths agree with `s390_insn`.
- Hardware-capability-sensitive tests should cover paths gated by MI2, MI3, VX, VXE, DFP, MSA, and related flags because the header exposes feature predicates used by selector code.
- Debug traces using `VEX_TRACE_VCODE` and pretty-printers are useful smoke signals: malformed instruction variants should be visible as bad or missing printed pseudo-instructions before emission.

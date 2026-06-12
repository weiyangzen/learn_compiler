# Research: sources/valgrind/VEX/priv/guest_mips_defs.h

## Purpose

This header defines the private MIPS guest-facing interfaces used inside VEX: the MIPS instruction decoder entry point, optimiser helper hooks, guest-state layout exports, dirty-helper declarations, floating/MSA operation enums, endianness selection, and condition-code enum.

## Important APIs/Data Structures

- `disInstr_MIPS(...)` is the MIPS implementation of the generic `DisOneInstrFn` contract.
- `guest_mips32_spechelper` and `guest_mips64_spechelper` are optimiser hooks for specialising helper calls.
- `guest_mips32_state_requires_precise_mem_exns` and `guest_mips64_state_requires_precise_mem_exns` describe guest-state ranges requiring precise memory exceptions.
- `mips32Guest_layout` and `mips64Guest_layout` export guest-state layout descriptors.
- `flt_op` enumerates scalar floating-point operations used by FCSR dirty helpers.
- `msa_flt_op` enumerates MSA floating/vector operations used by MSACSR dirty helpers.
- `MIPS_IEND` selects `Iend_LE` or `Iend_BE` from `_MIPSEL`.
- Dirty helpers include `mips_dirtyhelper_rdhwr`, `mips_dirtyhelper_calculate_FCSR_fp32`, `mips_dirtyhelper_calculate_FCSR_fp64`, `mips_dirtyhelper_calculate_MSACSR`, and `mips_dirtyhelper_get_MSAIR`.
- `MIPSCondcode` enumerates condition-code names and their flag interpretations.

## Control Flow

This file has no implementation flow. It routes MIPS translation through the generic VEX block driver by declaring `disInstr_MIPS`, routes helper-call optimisation through the two `spechelper` hooks, and routes generated dirty calls through the FCSR/MSA/RDHWR helper declarations.

## Dependencies

The header includes `libvex_basictypes.h` for VEX scalar types and `guest_generic_bb_to_IR.h` for `DisResult` and the generic instruction-disassembly contract. It also relies on MIPS guest-state types and `VexGuestLayout` definitions being available to implementation files that include it alongside public MIPS guest headers.

## Integration Points

`guest_mips_helpers.c` implements the helper/layout/precise-exception functions declared here. MIPS `toIR` code implements `disInstr_MIPS` and emits dirty calls using the enum values declared here. The generic `bb_to_IR` driver consumes `disInstr_MIPS` through the `DisOneInstrFn` signature.

## Risks

- The `flt_op` and `msa_flt_op` enum values are ABI-like contracts between decoder-emitted helper calls and helper switch statements; reordering them without updating call sites would silently change behaviour.
- `MIPS_IEND` depends on compile-time target macros and must match the guest mode being built.
- The header states it is private to MIPS guest code; broader inclusion can create coupling to internal helper enums and layouts.

## Test/Build Signals

Build signals include successful compilation of MIPS decoders and helpers against this header. Runtime or IR tests should verify emitted dirty helper enum values reach the intended cases, MIPS32/MIPS64 guest layouts expose correct SP/FP/IP offsets, and condition-code users map enum names to the expected flag logic.

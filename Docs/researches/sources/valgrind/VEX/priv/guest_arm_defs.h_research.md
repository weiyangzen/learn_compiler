# Research: sources/valgrind/VEX/priv/guest_arm_defs.h

## Purpose

`guest_arm_defs.h` is the private ARM guest interface for VEX. It is explicitly scoped to the guest-arm implementation and exposes the ARM-to-IR decoder entry point, optimizer helper-specialization hook, guest-state layout descriptor, ARM condition-code helper declarations, crypto dirty-helper declarations, and shared ARM condition-code constants. The file is not an implementation unit; it is the contract used by the ARM decoder, helper implementation, optimizer, and generic guest-state machinery.

## Important APIs/data structures

- `disInstr_ARM(IRSB*, const UChar*, Long, Addr, VexArch, const VexArchInfo*, const VexAbiInfo*, VexEndness, Bool)` converts one ARM instruction into VEX IR and returns a `DisResult`.
- `guest_arm_spechelper(const HChar*, IRExpr**, IRStmt**, Int)` lets the optimizer replace selected runtime helper calls with equivalent IR expressions.
- `guest_arm_state_requires_precise_mem_exns(Int, Int, VexRegisterUpdates)` tells VEX whether guest-state register updates in a byte-offset range require precise memory exceptions.
- `armGuest_layout` exports the `VexGuestLayout` description for `VexGuestARMState`.
- Clean helper declarations expose deferred ARM flag evaluation:
  - `armg_calculate_flags_nzcv`
  - `armg_calculate_flag_c`
  - `armg_calculate_flag_v`
  - `armg_calculate_condition`
  - `armg_calculate_flag_qc`
- Dirty helper declarations expose AES, SHA, and polynomial multiply helpers returning `V128` through an output pointer because clean helpers cannot directly return that vector type.
- `ARMG_CC_SHIFT_*` and `ARMG_CC_MASK_*` define CPSR bit positions for `N`, `Z`, `C`, `V`, and `Q`.
- `ARMG_CC_OP_*` enumerates flag-thunk operation kinds: copy, add, subtract, add-with-carry, subtract-with-borrow, logic, multiply, and long multiply.
- `ARMCondcode` enumerates ARM condition codes from `EQ` through `NV`, with comments documenting each condition's flag predicate.

## Control flow

As a header, this file does not execute control flow, but it defines the dataflow contract that runtime and optimizer code must follow. Translated ARM instructions record the most recent flag-setting operation as a four-word thunk: `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_DEP3`/`CC_NDEP`. Later helper calls use the operation code to interpret dependencies and compute `NZCV`, individual carry/overflow flags, or a condition-code boolean.

The condition helper ABI packs `ARMCondcode << 4 | cc_op` into one word, so the comment warns that all `ARMG_CC_OP_*` values must remain in the low 4-bit range. Dirty helpers accept 32-bit ARM vector lanes and return a `V128` through an aligned output pointer; the implementations are declared here and defined elsewhere.

## Dependencies

The header depends on `libvex_basictypes.h` for VEX integer and architecture types and on `guest_generic_bb_to_IR.h` for `DisResult`. The declared functions also depend by type on IR structures (`IRSB`, `IRExpr`, `IRStmt`), architecture metadata (`VexArchInfo`, `VexAbiInfo`), guest layout (`VexGuestLayout`), register-update policy (`VexRegisterUpdates`), and vector storage (`V128`) made available through included VEX headers and transitive declarations.

The flag-thunk constants are consumed by generated IR and helper implementations, so their numeric meanings are ABI-like inside VEX. The dirty-helper declarations are coupled to ARM decoder call generation and to helper definitions in `guest_arm_helpers.c`.

## Integration points

`disInstr_ARM` is the public private-side entry point used by generic basic-block-to-IR conversion for ARM guests. `guest_arm_spechelper` integrates with `iropt` to reduce helper calls when arguments are constant or recognizable. `guest_arm_state_requires_precise_mem_exns` and `armGuest_layout` integrate guest ARM state with instrumentation, Memcheck definedness tracking, stack-pointer/instruction-pointer discovery, and precise exception decisions.

The condition-code constants integrate the decoder with helper code: the decoder must write `CC_DEP*` fields according to the table in this header, and helpers must interpret them exactly the same way. The header also bridges 32-bit ARM crypto instruction translation to shared crypto helper implementations used by the 64-bit ARM side.

## Risks

The highest-risk area is the flag-thunk ABI. If a decoder writes stale or undefined values into unused `CC_DEP*` fields, Memcheck can report false positives because it cannot infer that some fields are unused for a given `CC_OP`. If an operation enum value grows beyond 4 bits, `armg_calculate_condition` argument packing breaks.

Helper signatures are fragile because generated IR emits calls matching these exact prototypes. Changes here must be synchronized with ARM instruction translation. Dirty helpers also have lane-order and alignment assumptions; mismatches can silently corrupt crypto/vector semantics. The `ARMCondNV` comment notes architectural deprecation and possible future reuse, so treating it as a simple never-condition outside the intended decoder paths would be risky.

## Test/build signals

Build signals include successful compilation of ARM VEX translation units that include this header and successful linkage against the declared helpers and `armGuest_layout`. Runtime/test signals should cover ARM instructions that set and consume flags, conditional execution across all `ARMCondcode` cases, Thumb unconditional condition fast paths, Memcheck definedness behavior around `CC_DEP*` fields, precise stacktrace behavior for guest SP/PC/R7/R11 updates, and AES/SHA/PMULL helper call generation. Because this file defines interface contracts rather than executable tests, regressions usually appear as compiler/linker signature failures, optimizer assertion failures, incorrect conditional execution, or Valgrind guest-state instrumentation anomalies.

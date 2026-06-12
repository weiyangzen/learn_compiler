# Research: sources/valgrind/VEX/priv/guest_arm_helpers.c

## Purpose

`guest_arm_helpers.c` implements runtime and translation-time support for ARM guest code in VEX. It provides clean helpers for deferred ARM condition-code evaluation, dirty helpers for ARM crypto/vector operations, optimizer specializations that replace selected helper calls with direct IR, LibVEX client helpers for ARM CPSR/guest-state setup, and the guest-state layout/precise-exception policy used by the optimizer and instrumentation clients.

## Important APIs/data structures

- Static flag helpers `armg_calculate_flag_n` and `armg_calculate_flag_z` compute `N` and `Z` from a flag thunk.
- Exported clean helpers `armg_calculate_flag_c`, `armg_calculate_flag_v`, `armg_calculate_flags_nzcv`, `armg_calculate_flag_qc`, and `armg_calculate_condition` are called from generated code.
- Dirty helpers `armg_dirtyhelper_AESE`, `AESD`, `AESMC`, `AESIMC`, `SHA1*`, `SHA256*`, `SHA1H`, and `VMULLP64` reconstruct 64-bit halves from ARM 32-bit arguments and delegate to ARM64 helper implementations.
- `guest_arm_spechelper` recognizes selected calls to `armg_calculate_condition`, `armg_calculate_flag_c`, and `armg_calculate_flag_v`, returning optimized `IRExpr` trees when safe.
- `LibVEX_GuestARM_get_cpsr` materializes a CPSR-like value from `VexGuestARMState`.
- `LibVEX_GuestARM_initialise` clears and initializes all tracked ARM guest state fields.
- `guest_arm_state_requires_precise_mem_exns` marks ranges overlapping SP, PC, R11, or R7 as requiring precise memory exceptions, with a narrower SP-only mode for `VexRegUpdSpAtMemAccess`.
- `armGuest_layout` describes total guest-state size, stack/instruction pointer offsets, and fields Memcheck should treat as always defined.

## Control flow

Flag evaluation is thunk-driven. The decoder records `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, and `guest_CC_NDEP`; each helper switches on `cc_op` and interprets the dependency words according to the operation. `ADD`, `SUB`, `ADC`, and `SBB` compute arithmetic results and derive flags; `LOGIC` uses the result plus shifter carry/old overflow; `MUL` and `MULL` preserve old carry/overflow while deriving `N` and `Z`; `COPY` extracts flags already stored in CPSR bit positions. Invalid helper calls print diagnostic data and panic.

`armg_calculate_flags_nzcv` calls the individual `N`, `Z`, `C`, and `V` helpers and shifts each result into CPSR bit positions. `armg_calculate_condition` unpacks `cond_n_op` into condition and operation, skips all flag work for `ARMCondAL`, computes only the needed flags for each condition family, and applies the low-bit inversion convention used by paired ARM conditions such as `EQ`/`NE` and `HS`/`LO`.

Crypto dirty helpers follow a simple wrapper flow: assert the output pointer has at least 8-byte alignment, combine incoming 32-bit lane arguments into high and low `ULong` values, then call the corresponding `arm64g_dirtyhelper_*` implementation. `VMULLP64` maps to the ARM64 polynomial multiply helper `arm64g_dirtyhelper_PMULLQ`.

`guest_arm_spechelper` first counts helper-call arity, then checks the helper name. For constant `cond_n_op` values it emits IR comparisons for common `SUB`, `SBB`, `LOGIC`, and `COPY` condition cases. It also has a Thumb-focused `ARMCondAL` fast path that scans the previous 16 IR statements for a temporary defined as `Or32(..., 0xE0)`. The carry and overflow helper specializations similarly replace selected `LOGIC`, `SUB`, and `SBB` cases with direct IR.

Guest-state client functions are linear: `LibVEX_GuestARM_get_cpsr` calculates flags, adds Q and GE bits, sets user mode, and mirrors Thumb state from `guest_R15T`; `LibVEX_GuestARM_initialise` zeroes host event-check fields, core registers, flag thunk state, metadata fields, vector registers, FPSCR, thread pointer fields, and IT state.

## Dependencies

This file includes core VEX type, IR, and utility headers: `libvex_basictypes.h`, `libvex_emnote.h`, `libvex_guest_arm.h`, `libvex_ir.h`, `libvex.h`, `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, and `guest_arm_defs.h`. It also includes `guest_arm64_defs.h` specifically for shared crypto helper functions.

The implementation depends on constants and condition-code enums declared in `guest_arm_defs.h`, on `VexGuestARMState` field layout from `libvex_guest_arm.h`, on IR constructors and operations from `libvex_ir.h`, and on utility functions/macros such as `vassert`, `vpanic`, `vex_printf`, `vex_streq`, `toBool`, and `offsetof`.

## Integration points

Generated ARM IR calls the clean helpers when a translated instruction or conditional execution needs flags that were deferred in the guest-state thunk. Generated IR also calls dirty helpers for ARM AES/SHA/polynomial multiply instructions. The helper signatures are therefore tightly coupled to `guest-arm/toIR.c` call construction, as the file comment warns.

The optimizer calls `guest_arm_spechelper` to turn helper calls into primitive IR, reducing runtime helper overhead and exposing comparisons to later optimization passes. LibVEX clients use `LibVEX_GuestARM_initialise` and `LibVEX_GuestARM_get_cpsr` when creating or inspecting an ARM guest state. Instrumenters and Memcheck use `armGuest_layout` and `guest_arm_state_requires_precise_mem_exns` to decide which guest fields need definedness tracking and precise updates around memory operations.

## Risks

Flag semantics are the main correctness risk. The helper code assumes dependency fields are zero-extended when they carry one or two useful bits, and it asserts those invariants in carry/overflow paths. A decoder-side mismatch can cause wrong condition execution, false Memcheck reports, or runtime assertions.

The `guest_arm_spechelper` replacements must return exact 0-or-1 32-bit values. Any expression that leaves high bits set violates the helper ABI and can change conditional control flow. The Thumb `CondAL` optimization is intentionally described as a constrained shortcut: it assumes the OR input cannot set bits 7:4 and only scans a bounded window of preceding statements.

Crypto helper wrappers are sensitive to lane ordering, alignment, and the shared ARM64 helper ABI. Since the ARM wrappers build `ULong` halves from 32-bit arguments, a swapped argument order would produce valid-looking but wrong vector results. The CPSR accessor is intentionally incomplete for ITSTATE and some exception mask bits, so it is suitable for the current VEX model but should not be treated as a full architectural CPSR reconstruction.

Precise-exception policy is performance-sensitive: returning true too broadly slows generated code, while missing SP/PC/R7/R11 updates can hurt stack traces or exception recovery. `armGuest_layout` always-defined entries affect Memcheck behavior, so adding or removing fields there can hide undefinedness bugs or introduce noise.

## Test/build signals

Build signals include successful compilation/linkage of this helper unit with ARM and ARM64 helper declarations, with no helper signature drift against generated IR call sites. Runtime signals should include tests for arithmetic and logical flag-setting instructions, carry/overflow edge cases for `ADD`, `SUB`, `ADC`, and `SBB`, long multiply zero/negative behavior, conditional execution for all ARM condition families, and Thumb unconditional condition optimization.

Optimizer signals include IR dumps or regression tests showing helper calls specialized into `Cmp*`, shifts, masks, and `ITE` expressions for the supported cases while unsupported cases safely remain helper calls. Crypto signals include AES, SHA1, SHA256, and polynomial multiply instruction tests comparing output vectors against architectural expectations. Guest-state signals include initial zero state, CPSR reconstruction of `NZCV`, Q, GE, user mode, and Thumb bit, plus Valgrind/Memcheck runs that confirm stack traces and precise memory exception behavior around SP, PC, R7, and R11 updates.

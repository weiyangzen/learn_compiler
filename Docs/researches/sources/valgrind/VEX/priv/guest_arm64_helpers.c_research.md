# Research: sources/valgrind/VEX/priv/guest_arm64_helpers.c

## Purpose

`guest_arm64_helpers.c` implements host-compiled helper routines used by generated VEX IR for ARM64 guest code. It covers deferred NZCV flag evaluation, condition evaluation, CRC helpers, ARM64 system-register reads, PMULL/AES/SHA instruction helpers, translation-time helper specialisation, guest architectural-state accessors, initialisation, precise-memory-exception policy, and the ARM64 guest-state layout descriptor.

The file is on a sensitive ABI boundary: helper calls are emitted by the ARM64 translator and executed from generated host machine code. Its own comment warns that helper signatures must be changed only with matching changes in `guest_arm64_toIR.c`.

## Important APIs and Data Structures

- Flag helpers:
  - Static `arm64g_calculate_flag_n`, `arm64g_calculate_flag_z`, and `arm64g_calculate_flag_v`.
  - Exported `arm64g_calculate_flag_c`.
  - Exported `arm64g_calculate_flags_nzcv`, which packs N/Z/C/V into bits 31:28.
  - Exported `arm64g_calculate_condition`, which decodes `(ARM64Condcode << 4) | ARM64G_CC_OP_*`.
- Guest-state helpers:
  - `LibVEX_GuestARM64_put_nzcv_c` recomputes NZCV, overrides carry, and canonicalises the thunk to `COPY`.
  - `LibVEX_GuestARM64_get_nzcv` materialises the current NZCV from the deferred thunk.
  - `LibVEX_GuestARM64_get_fpsr` and `LibVEX_GuestARM64_set_fpsr` expose the QC flag through FPSR bit 27.
  - `LibVEX_GuestARM64_initialise` zeroes `VexGuestARM64State` and sets `guest_CC_OP` to `ARM64G_CC_OP_COPY`.
- CRC helpers:
  - `arm64g_calc_crc32{b,h,w,x}` use polynomial `0xEDB88320`.
  - `arm64g_calc_crc32c{b,h,w,x}` use polynomial `0x82F63B78`.
- Dirty sysreg helpers:
  - `arm64g_dirtyhelper_MRS_CNTVCT_EL0`, `CNTFRQ_EL0`, `MIDR_EL1`, `ID_AA64PFR0_EL1`, `ID_AA64MMFR0_EL1`, `ID_AA64MMFR1_EL1`, `ID_AA64ISAR0_EL1`, and `ID_AA64ISAR1_EL1`.
- Crypto/vector helpers:
  - `arm64g_dirtyhelper_PMULLQ`.
  - AES helpers using `aesMapSubBytes`, `aesMapInvSubBytes`, `rj_xtime`, `aesMixColumn`, and `aesInvMixColumn`.
  - SHA helpers using rotate primitives and SHA choose/majority/parity/hash functions.
- Optimiser hook:
  - `guest_arm64_spechelper` rewrites selected constant condition-helper calls into direct VEX IR expressions.
- Layout/precision APIs:
  - `guest_arm64_state_requires_precise_mem_exns`.
  - `arm64Guest_layout`, including always-defined fields.

## Control Flow

Flag evaluation is switch-driven by `ARM64G_CC_OP_*`. Each per-flag helper handles `COPY`, arithmetic, ADC/SBC, and logic thunks. Arithmetic cases recompute the operation result from `cc_dep1`, `cc_dep2`, and sometimes `cc_dep3`; logic cases use `cc_dep1` as the already-computed result and force C/V to zero. Invalid operations print diagnostic context and call `vpanic`.

`arm64g_calculate_flags_nzcv` calls the four per-flag helpers, masks each to one bit, and shifts into ARM64 NZCV positions. `arm64g_calculate_condition` splits `cond_n_op` into condition and operation, calculates only the flags needed for the requested condition, and uses the condition low bit as an inversion bit for paired conditions such as EQ/NE and CS/CC. `AL` and `NV` both return 1.

CRC helpers initialise `crc` from the masked input width XORed with the accumulator, then iterate once per input bit and apply the selected polynomial when the low bit is set.

System-register helpers use inline `mrs` only when compiled for AArch64, otherwise return zero. Several ID-register helpers mask or clamp exposed feature fields through macros from the ARM64 sysreg definitions, so the guest observes only supported features.

The PMULL helper performs a 64-iteration carry-less multiply into a `V128` out parameter using branchless bit masks. AES helpers load `argHi/argLo` into a `V128`, perform SubBytes/ShiftRows or inverse operations, and mix columns in four 4-byte chunks. SHA helpers similarly load scalar arguments into `V128` temporaries, run fixed rounds or schedule updates, then write the output vector.

`guest_arm64_spechelper` first counts helper arity and then recognises `arm64g_calculate_condition`. When the first argument is a constant condition/op pair, it returns equivalent direct IR for common SUB32, SUB64, LOGIC32, LOGIC64, and COPY cases; otherwise it returns `NULL`.

State-layout control is offset-range based. `guest_arm64_state_requires_precise_mem_exns` returns true for overlaps with SP, PC, X29, or X30, with a special early false when the policy only cares about stack-pointer updates and the range does not overlap SP. `arm64Guest_layout` records state size, SP/IP offsets, and eight always-defined state regions.

## Dependencies

- VEX core headers: `libvex_basictypes.h`, `libvex_emnote.h`, `libvex_ir.h`, and `libvex.h`.
- ARM64 public guest headers: `libvex_guest_arm64.h` and `libvex_guest_arm64_sysregs.h`.
- VEX private support: `main_util.h`, `main_globals.h`, `guest_generic_bb_to_IR.h`, and `guest_arm64_defs.h`.
- Relies on `VexGuestARM64State`, `V128`, `IRExpr`, `IRStmt`, `IRConst`, `IRTemp`, `Iop_*`, `VexGuestLayout`, `VexRegisterUpdates`, `vassert`, `vpanic`, `vex_printf`, `vex_bzero`, and sysreg field-mask macros.
- Uses compiler/host architecture preprocessor checks for AArch64 inline assembly.

## Integration Points

- Generated ARM64 IR calls the exported clean helpers for NZCV, carry, condition, and CRC calculations.
- Generated ARM64 IR calls dirty helpers for sysreg reads and for 128-bit-result operations such as PMULL, AES, and SHA.
- The ARM64 decoder must pass helper arguments in exactly the order and width expected here, particularly the `V128` split into high/low `ULong` arguments and the flag thunk fields.
- `iropt` calls `guest_arm64_spechelper` to fold helper calls into direct IR, reducing runtime helper calls for common conditional branches and comparisons.
- LibVEX clients use the `LibVEX_GuestARM64_*` functions to initialise and inspect guest ARM64 state.
- Instrumentation and Memcheck use `arm64Guest_layout` to identify SP/IP and always-defined fields, and use `guest_arm64_state_requires_precise_mem_exns` to preserve precise exceptions for key registers.

## Risks

- Helper ABI drift is the largest risk. Any signature, argument order, width, or out-parameter convention change must be mirrored in the translator-generated IR.
- Flag-thunk semantics are subtle. ADC/SBC assert that `oldC` is one bit, while `COPY` expects NZCV in bits 31:28. Bad thunk construction can produce wrong branches, wrong condition flags, or helper panics.
- `arm64g_calculate_condition` depends on `ARM64G_CC_OP_*` fitting into four bits because it masks `cond_n_op & 0xF`.
- The optimiser specialisations must produce exactly 0 or 1 in a 64-bit result. A rewrite that preserves truthiness but leaves high bits set would violate helper semantics.
- Crypto helpers operate through `V128` lane arrays (`w8`, `w32`, `w64`), so lane ordering and host endianness assumptions are critical.
- System-register helpers expose host values conditionally and mask only selected fields. Comments in the MMFR1 path note uncertainty about supported feature filtering.
- Non-AArch64 fallback returns zero for sysregs. That is build-portable, but tests that assume realistic sysreg values must be architecture-aware.
- Dirty helpers for pure vector operations are "dirty" only because the helper ABI cannot return `V128`; treating them as having arbitrary side effects in optimisation decisions could limit optimisation.
- The profiling block under `PROFILE_NZCV_FLAGS` is normally disabled; if enabled, its `NOTE_EVAL` macro references `cond` rather than the `_cond` macro parameter, which is harmless only in current call contexts where a local `cond` exists.

## Test and Build Signals

- A normal VEX build checks header/implementation consistency and AArch64 conditional inline assembly compilation on the relevant host.
- Unit or integration tests should compare NZCV and condition results for ADD, SUB, ADC, SBC, and logic operations across 32-bit and 64-bit edge cases: zero, sign bit, carry, borrow, and signed overflow.
- Optimiser tests should verify that constant `arm64g_calculate_condition` calls for SUB32/SUB64/LOGIC/COPY become direct IR comparisons and still produce a 64-bit 0/1 result.
- CRC tests should cover all operand widths for CRC32 and CRC32C with known vectors.
- Crypto instruction tests should compare PMULL, AESE/AESD/AESMC/AESIMC, SHA1, SHA256, and SHA512 helpers against architectural reference outputs, paying attention to vector lane order.
- Sysreg tests need host-aware expectations: AArch64 builds can read actual registers with masked feature fields, while non-AArch64 builds return zero.
- Guest-state tests should confirm `LibVEX_GuestARM64_initialise` zeroes the state and sets `guest_CC_OP` to `COPY`, and that FPSR QC get/set collapses/expands `guest_QCFLAG` as intended.
- Instrumentation tests should exercise memory operations around SP, PC, X29, and X30 state offsets to catch regressions in precise-memory-exception policy and `arm64Guest_layout`.

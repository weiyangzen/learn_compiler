# Research: sources/valgrind/VEX/priv/guest_arm64_defs.h

## Purpose

`guest_arm64_defs.h` is the private ARM64 VEX interface shared by the ARM64 instruction decoder, helper implementation, optimiser, and guest-state layout code. It declares the ARM64-to-IR entry point, helper-specialisation hook, guest-state precision/layout descriptors, and the helper functions that generated IR may call at run time.

The file also defines the condition-code model used by the ARM64 frontend. ARM64 flags are represented as a deferred "flag thunk" made of `CC_OP`, `CC_DEP1`, `CC_DEP2`, and `CC_NDEP`; helpers later reconstruct NZCV or a condition result from those fields. This is central to both correctness and Memcheck definedness tracking.

## Important APIs and Data Structures

- `disInstr_ARM64(...)`: converts one ARM64 guest instruction into VEX IR and returns `DisResult`. The signature matches the generic `DisOneInstrFn` contract from `guest_generic_bb_to_IR.h`.
- `guest_arm64_spechelper(...)`: gives `iropt` architecture-specific rewrites for helper calls, especially flag/condition helpers.
- `guest_arm64_state_requires_precise_mem_exns(...)`: tells VEX/instrumentation whether a guest-state offset range requires precise memory exceptions under a `VexRegisterUpdates` policy.
- `arm64Guest_layout`: exported `VexGuestLayout` describing ARM64 guest-state size, stack pointer, instruction pointer, and always-defined state slices.
- Clean helper declarations:
  - `arm64g_calculate_flags_nzcv`
  - `arm64g_calculate_flag_c`
  - `arm64g_calculate_condition`
  - CRC32 and CRC32C helpers for byte, halfword, word, and doubleword operands.
- Dirty helper declarations:
  - MRS/sysreg readers for timer, frequency, CPU ID, and ARM64 feature registers.
  - 128-bit-return helpers for PMULL, AES, SHA1, SHA256, and SHA512 instruction support.
- Flag-position constants:
  - `ARM64G_CC_SHIFT_N`, `ARM64G_CC_SHIFT_Z`, `ARM64G_CC_SHIFT_C`, `ARM64G_CC_SHIFT_V`
  - `ARM64G_CC_MASK_C`
- `ARM64G_CC_OP_*`: enum values describing the deferred flag operation. Values include `COPY`, 32/64-bit add/subtract, ADC/SBC, and logic operations. The comment states these values must remain in the 0..15 range because `arm64g_calculate_condition` packs the operation into the low four bits of `cond_n_op`.
- `ARM64Condcode`: condition-code enum from `EQ` through `NV`, matching the ARM64 condition space.
- `ARM64VecESize`: vector element-size enum for halfword, singleword, and doubleword elements.

## Control Flow

The header has no executable control flow, but it defines important cross-file call flow:

1. The ARM64 frontend emits IR via `disInstr_ARM64`.
2. For flag-setting guest operations, generated IR stores a flag thunk rather than immediately computing NZCV.
3. Generated IR calls clean helpers when it needs a concrete NZCV value, carry flag, or condition result.
4. The optimiser may call `guest_arm64_spechelper` to replace some helper calls with direct IR comparisons.
5. Generated IR calls dirty helpers for operations that return `V128` or read host/system state.
6. VEX clients and instrumentation use `arm64Guest_layout` and `guest_arm64_state_requires_precise_mem_exns` to reason about guest-state layout and precise exceptions.

The flag-thunk comments are part of the control contract: every thunk field must be written even when a specific `CC_OP` does not use it. This avoids Memcheck false positives because Memcheck does not understand that unused dependency fields are semantically ignored by a given operation code.

## Dependencies

- Includes `libvex_basictypes.h` for VEX scalar types such as `ULong`, `UChar`, `Bool`, and `HChar`.
- Includes `guest_generic_bb_to_IR.h` for `DisResult` and decoder function-shape context.
- Uses public/private VEX IR and guest-state types by declaration, including `IRSB`, `IRExpr`, `IRStmt`, `VexArch`, `VexArchInfo`, `VexAbiInfo`, `VexEndness`, `VexRegisterUpdates`, `VexGuestLayout`, and `V128`.
- The function declarations are implemented or consumed by nearby ARM64 VEX implementation files, especially the helper implementation and the ARM64 decoder.

## Integration Points

- `guest_arm64_toIR.c` is expected to construct calls matching these helper signatures. The paired implementation warns that changing helper signatures requires changing the generated IR call sites.
- `iropt` integrates through `guest_arm64_spechelper`.
- Memcheck and other instrumentation integrate through the guest layout and always-defined state slices exposed by `arm64Guest_layout`.
- LibVEX clients depend on the same guest-state representation when reading or writing ARM64 architectural state.
- The dirty helper declarations are the ABI between generated VEX IR and host-compiled C implementations for sysregs and crypto/vector instructions.

## Risks

- The `ARM64G_CC_OP_*` enum values are ABI-like. Values must fit in four bits because the condition helper packs `(ARM64Condcode << 4) | cc_op`; adding too many operations without redesigning that encoding would corrupt condition decoding.
- The flag-thunk field-usage contract is subtle. Omitting writes to nominally unused dependency fields can produce false Memcheck undefined-value reports.
- Helper signatures are tightly coupled to generated IR call construction. A type, arity, or return convention mismatch would become a runtime translation/helper-call bug.
- `ARM64G_CC_MASK_C` uses `1 << 29` with an `int` literal. It is currently within signed 32-bit positive range, but the related shift/mask style should be handled carefully if widened or extended.
- Several commented-out `//ZZ` ARM32 remnants are intentionally inactive but can obscure the active ARM64 contract if copied blindly.
- Dirty helpers returning `V128` are declared with an out parameter because clean helpers cannot return 128-bit values in this helper ABI. Callers must preserve that convention.

## Test and Build Signals

- A successful VEX build validates that all declarations match their definitions and generated-code call sites.
- Runtime translation tests for ARM64 conditionals, flag-setting arithmetic, ADC/SBC, logical flag writes, CRC32/CRC32C, AES, SHA, PMULL, and MRS instructions are the meaningful behavioral signals.
- Memcheck tests involving undefined inputs to flag-setting operations can expose violations of the "write all thunk fields" rule.
- Optimisation tests or IR dumps should show `guest_arm64_spechelper` replacing selected condition-helper calls with direct comparison IR when `cond_n_op` is constant.
- Cross-host builds matter: some dirty helpers read ARM64 system registers only under `__aarch64__ && !__arm__`, so non-ARM64 builds should still compile and use fallback behavior in the implementation.

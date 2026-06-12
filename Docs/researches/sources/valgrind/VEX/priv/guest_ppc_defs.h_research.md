# Research: sources/valgrind/VEX/priv/guest_ppc_defs.h

## Purpose

This header is the private VEX interface for PowerPC guest support. It declares the PPC instruction-to-IR entry point, helper specialization hooks, guest-state layout metadata, precise-memory-exception predicates, public helper functions used by translated code, and instruction-mask constants for newer PPC vector and matrix operations.

## Important APIs and Data Structures

- `disInstr_PPC(...)` is the standard single-instruction translator entry point for PPC guest code.
- `guest_ppc32_spechelper` and `guest_ppc64_spechelper` are optimizer hooks for specializing helper calls.
- `guest_ppc32_state_requires_precise_mem_exns` and `guest_ppc64_state_requires_precise_mem_exns` describe which guest-state offset ranges require precise memory exceptions.
- `ppc32Guest_layout` and `ppc64Guest_layout` describe guest-state layout metadata for instrumentation.
- `PPCRoundingMode` models PPC floating-point rounding mode encodings distinct from IR rounding encodings.
- `PPCCmpF64Result` models PPC floating-point comparison result bits.
- `PPCG_FLAG_OP_*` enumerates arithmetic/shift operations used by flag calculation helper logic elsewhere in the PPC frontend.
- Clean helper declarations cover BCD/decimal conversion, floating classification, bfloat conversion, bit extraction/deposit, population count, vector evaluate, and `vbpermq`.
- Dirty helper declarations cover timebase/special-purpose register reads, vector load-shift, VSX permutation-control-vector generation, VSX matrix GER operations, `darn`, and copy/paste/abort instructions.
- Constants such as `XVI4GER8`, `XVF16GER2PP`, `XVBF16GER2NN`, `XVF64GERNN`, `COPY_INST`, `PASTE_INST`, `CPABORT_INST`, `SC_FLAG`, and `SCV_FLAG` encode instruction subtypes and syscall flags.

## Control Flow

The header has no runtime control flow. It groups declarations by frontend entry points, optimizer hooks, layout/query APIs, clean helpers, dirty helpers, and instruction constants. The implementation side in `guest_ppc_helpers.c` must match these prototypes, while the PPC translator emits calls to these helpers and uses the constants to select instruction-specific behavior.

## Dependencies

- `libvex_basictypes.h` supplies scalar VEX types.
- `libvex_guest_ppc32.h` and `libvex_guest_ppc64.h` define the guest-state structures passed to layout, dirty helper, and client-visible state functions.
- `guest_generic_bb_to_IR.h` supplies `DisResult`, `IRSB`, and the translator function contract.
- The helper declarations assume IR declarations from included VEX headers are visible in translation units that include this file.

## Integration Points

This header is the contract between the PPC decoder, the helper implementation file, VEX optimizer/instrumentation code, and generated host code. Translated PPC instructions call clean helpers when a pure helper result is enough and dirty helpers when guest state, host hardware instructions, or non-deterministic behavior is involved. The `SC_FLAG` and `SCV_FLAG` definitions are explicitly shared with coregrind syscall handling and assembly paths, so they are cross-subsystem constants rather than local helper values.

## Risks

- Helper signatures are ABI-like contracts with generated code; changing argument order, width, or return type requires synchronized translator updates.
- `SC_FLAG` and `SCV_FLAG` must remain consistent with coregrind syscall code outside this file.
- The instruction-mask constants are dense binary encodings; a wrong constant can route an instruction to the wrong matrix or vector behavior.
- `PPCG_FLAG_OP_*` order is part of helper call semantics and should not be rearranged without updating all users.
- The header mixes PPC32 and PPC64 declarations, so implementations must preserve width-specific layout and state behavior.

## Test and Build Signals

Compile and link signals should confirm that `guest_ppc_helpers.c` defines all helper symbols declared here and that the PPC translator agrees with the prototypes. Runtime test signals include PPC32 and PPC64 instruction translation, guest layout introspection, precise exception behavior around stack pointer/link register/current instruction address updates, BCD/DFP/vector helper correctness, VSX matrix operation coverage, and syscall handling that distinguishes `sc` from `scv` using the shared flags.

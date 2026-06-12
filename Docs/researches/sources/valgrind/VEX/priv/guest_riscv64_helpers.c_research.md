# Research: sources/valgrind/VEX/priv/guest_riscv64_helpers.c

## Purpose

This file implements runtime helper functions and guest-state metadata for the RISC-V 64-bit VEX front end. The generated code can call the `riscv64g_*` clean helpers to compute RISC-V floating-point exception flags and floating-point class masks, while LibVEX and optimizer infrastructure use the remaining functions to initialize and describe the guest state.

The implementation is split between host-RISC-V inline assembly paths and non-RISC-V stubs. On a 64-bit RISC-V host, helpers execute the corresponding hardware floating-point instruction after temporarily setting `frm` and clearing `fflags`, then read back `fflags` or `fclass`. On other hosts, the helpers currently return zero because no software simulation is implemented in this file.

## Important APIs/Data Structures

- `riscv64g_calculate_fflags_fsqrt_s`, `riscv64g_calculate_fflags_fsqrt_d`: compute exception flags for square-root operations.
- `riscv64g_calculate_fflags_fcvt_*`: compute flags for float/integer and float/float conversions across single precision, double precision, 32-bit integer, and 64-bit integer forms.
- `riscv64g_calculate_fflags_fadd_*`, `riscv64g_calculate_fflags_fmul_*`, `riscv64g_calculate_fflags_fdiv_*`: compute flags for binary arithmetic.
- `riscv64g_calculate_fflags_fmin_*`, `riscv64g_calculate_fflags_fmax_*`, `riscv64g_calculate_fflags_feq_*`, `riscv64g_calculate_fflags_flt_*`, `riscv64g_calculate_fflags_fle_*`: compute flags for min/max and comparison instructions whose rounding mode is unused.
- `riscv64g_calculate_fflags_fmadd_s` and `riscv64g_calculate_fflags_fmadd_d`: compute flags for fused multiply-add; the translator also uses them for sign-adjusted fused variants.
- `riscv64g_calculate_fclass_s` and `riscv64g_calculate_fclass_d`: return the architectural class mask for single and double operands.
- `guest_riscv64_spechelper`: translation-time helper specializer hook; currently returns `NULL`.
- `LibVEX_GuestRISCV64_initialise`: zeroes a `VexGuestRISCV64State`.
- `guest_riscv64_state_requires_precise_mem_exns`: requires precise memory exceptions for guest `x2`/SP, `x8`/FP, and `pc`, with a narrower SP-only rule under `VexRegUpdSpAtMemAccess`.
- `riscv64guest_layout`: `VexGuestLayout` describing total guest-state size, SP/FP/IP offsets and sizes, and always-defined fields.

The macro families `CALCULATE_FFLAGS_UNARY64_F`, `CALCULATE_FFLAGS_UNARY64_IF`, `CALCULATE_FFLAGS_UNARY64_FI`, `CALCULATE_FFLAGS_BINARY64`, `CALCULATE_FFLAGS_BINARY64_IFF`, `CALCULATE_FFLAGS_TERNARY64`, and `CALCULATE_FCLASS` generate the actual helper bodies.

## Control Flow

Each floating-point flag helper is a thin wrapper around a macro:

1. Save the current host `fcsr` into `t0`.
2. Write the requested RISC-V rounding mode to `frm` when relevant.
3. Clear `fflags`.
4. Execute the target floating-point instruction using temporary integer or floating-point registers.
5. Read `fflags` into the C return variable.
6. Restore the original host `fcsr`.
7. Return the low flag bits as a `UInt`.

For min/max and comparisons, local `rm_RISCV = 0` is introduced only to satisfy the macro interface. For fused multiply-add, the ternary macro follows the same save/clear/execute/read/restore pattern with three operands. For classification, `CALCULATE_FCLASS` executes `fclass.s` or `fclass.d` and returns the result directly.

The guest-state precision function computes byte ranges for SP, FP, and PC using `offsetof`, checks whether the requested `[minoff, maxoff]` interval overlaps those ranges, and returns `True` for required precision. In `VexRegUpdSpAtMemAccess` mode, a non-overlap with SP returns `False` immediately.

## Dependencies

- `libvex_guest_riscv64.h` defines `VexGuestRISCV64State` and guest-state fields.
- `guest_riscv64_defs.h` provides the declarations implemented here and the shared private interface.
- `main_util.h` supplies `vex_bzero` and assertion/layout support.
- The inline assembly path depends on compiling on `__riscv` with `__riscv_xlen == 64` and on assembler support for the named RISC-V floating-point instructions and CSRs.
- The layout code depends on field names such as `guest_x0`, `guest_x2`, `guest_x8`, `guest_pc`, `guest_EMNOTE`, `guest_CMSTART`, `guest_CMLEN`, and `guest_NRADDR` in `VexGuestRISCV64State`.

## Integration Points

- `guest_riscv64_toIR.c` emits clean helper calls to these `riscv64g_calculate_*` functions for instructions that need architecturally accurate `fflags` or `fclass`.
- `accumulateFFLAGS` in the translator ORs the helper return value into guest `fcsr`, so helper outputs directly affect guest-visible floating-point status.
- `riscv64guest_layout` integrates with generic VEX guest-state handling and tools that need SP/FP/IP offsets or always-defined fields.
- `LibVEX_GuestRISCV64_initialise` is visible to LibVEX clients and provides the initial zeroed guest state.
- `guest_riscv64_state_requires_precise_mem_exns` is an optimizer-facing hook controlling register-update precision around memory accesses.

## Risks

- On non-64-bit-RISC-V hosts, every flag and class helper returns zero. That means translated RISC-V floating-point code will not get accurate `fflags` or `fclass` results unless another layer compensates.
- The inline assembly mutates host floating-point control state. The macros restore `fcsr`, but any missing clobber, compiler constraint issue, or abnormal path would risk host-state leakage.
- Helper signatures are coupled to CCall construction in the translator. Signature drift can create build failures or, worse, generated-code ABI mismatches.
- `CALCULATE_FFLAGS_BINARY64` uses the first input operand as the destination register in inline assembly. This is intentional for flag extraction but relies on compiler constraints preserving operand validity.
- `guest_riscv64_state_requires_precise_mem_exns` intentionally trades performance for backtrace correctness on SP/FP/PC. Expanding or shrinking the set changes tool behavior.
- `putFReg32` in the translator has a TODO about Memcheck and NaN boxing; this helper file's layout marks only selected fields always-defined, so floating-register definedness behavior should be tested when changing FP support.

## Test/Build Signals

- Build on a 64-bit RISC-V host validates inline assembly mnemonics, CSR access, constraints, and helper signatures.
- Build on non-RISC-V hosts validates the stub macro paths and link availability but not architectural flag correctness.
- Floating-point instruction tests should check `fflags`, `frm`, `fcsr`, conversions, comparisons, min/max, fused multiply-add, and `fclass` results against hardware expectations.
- Guest-state initialization tests should confirm zeroed state through `LibVEX_GuestRISCV64_initialise`.
- Tool tests involving stack traces and precise memory exceptions exercise the SP/FP/PC precision policy and guest layout indirectly.

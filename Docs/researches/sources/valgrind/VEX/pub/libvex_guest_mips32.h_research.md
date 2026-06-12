# Research: sources/valgrind/VEX/pub/libvex_guest_mips32.h

## Purpose
`libvex_guest_mips32.h` defines LibVEX's public MIPS32 guest CPU state layout, including integer, floating-point, DSP, CP0, LL/SC, and MSA vector state.

## Important APIs/data structures
`VexGuestMIPS32State` contains event-check fields, registers `guest_r0` through `guest_r31`, `guest_PC`, `guest_HI`, `guest_LO`, 32 64-bit FPU registers, FPU control/status fields `guest_FIR`, `guest_FCCR`, `guest_FEXR`, `guest_FENR`, `guest_FCSR`, user-local register `guest_ULR`, `guest_EMNOTE`, cache-maintenance fields `guest_CMSTART` and `guest_CMLEN`, `guest_NRADDR`, `guest_COND`, DSP control and accumulators, CP0 status/config fields, LL/SC fields, 32 MSA `V128` vector registers, `guest_MSACSR`, and 64-bit LL data support.

The only public function is `LibVEX_GuestMIPS32_initialise`. Macros define `MIPS_CP0_STATUS_FR` and `MIPS_CONF5_FRE`.

## Control flow
Clients initialize state through the helper, then generated code accesses fixed offsets. MIPS condition and floating-point modes are represented by explicit fields rather than by querying host CPU state. LL/SC emulation uses the stored address/data fields when fallback behavior is needed.

## Dependencies
The header includes `libvex_basictypes.h`. It integrates with MIPS hardware capability macros in `libvex.h`, especially ISA-level, PRId, DSP, MSA, and FP mode helpers.

## Integration points
This layout is selected for `VexArchMIPS32`. `VexAbiInfo.guest_mips_fp_mode` and `guest__use_fallback_LLSC` affect how translations interpret the FPU and LL/SC fields. The pseudo-registers satisfy the cross-architecture contract from `libvex.h`.

## Risks
`guest_r0` is architecturally hardwired to zero, so generated code and state initialization must preserve that invariant. MIPS FP mode is subtle because FR/FRE bits affect register interpretation. DSP and MSA fields greatly increase layout size and offset sensitivity. LL/SC fallback state must be invalidated correctly to avoid false store-conditional success.

## Test/build signals
The `_Static_assert` checks 16-byte total size alignment. Runtime signals include default initialization, preservation of `r0 == 0`, FP mode tests around `MIPS_CP0_STATUS_FR` and `MIPS_CONF5_FRE`, MSA register access tests, and LL/SC fallback tests.

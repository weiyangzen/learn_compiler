# Research: sources/valgrind/VEX/pub/libvex_guest_mips64.h

## Purpose
`libvex_guest_mips64.h` defines LibVEX's public MIPS64 guest CPU state layout and initialization API.

## Important APIs/data structures
`VexGuestMIPS64State` contains event-check fields, 64-bit registers `guest_r0` through `guest_r31`, `guest_PC`, `guest_HI`, `guest_LO`, 32 64-bit floating-point registers, FPU status/control fields, `guest_CP0_status`, user-local register `guest_ULR`, `guest_EMNOTE`, `guest_COND`, cache-maintenance fields `guest_CMSTART` and `guest_CMLEN`, `guest_NRADDR`, LL/SC fields, 32 MSA `V128` vector registers, and `guest_MSACSR`.

The public function is `LibVEX_GuestMIPS64_initialise`. The header also defines `MIPS_CP0_STATUS_FR` and includes `libvex_emnote.h` for the emulation-note type.

## Control flow
After initialization, translations read and write this fixed layout directly. Floating-point, condition, and LL/SC behavior are represented explicitly in guest-state fields. The layout mirrors MIPS32 conceptually but widens integer, PC, HI/LO, cache-maintenance, and LL/SC address/data state to 64 bits.

## Dependencies
The header includes `libvex_basictypes.h` and `libvex_emnote.h`. It depends on top-level MIPS capability encoding in `libvex.h` for ISA revision, FP mode, DSP, and MSA availability.

## Integration points
This layout is selected for `VexArchMIPS64`. `VexAbiInfo.guest_mips_fp_mode` and fallback LL/SC policy control how the translator uses `guest_CP0_status`, FPU registers, and LL/SC fields. `guest_EMNOTE`, `guest_CMSTART`, `guest_CMLEN`, and `guest_NRADDR` implement the common LibVEX pseudo-register contract.

## Risks
The LP64-only size assertion means non-LP64 builds receive less compile-time checking. MIPS64 FP register interpretation can differ by FR mode, and exposing the wrong mode causes incorrect register pairing. Vector registers and LL/SC state are offset-sensitive. `guest_r0` must remain hardwired to zero.

## Test/build signals
The LP64 `_Static_assert` checks 16-byte size alignment. Runtime signals include initialization tests, `r0` zero invariants, FP mode tests around `MIPS_CP0_STATUS_FR`, MSA access tests, and fallback LL/SC success/failure cases.

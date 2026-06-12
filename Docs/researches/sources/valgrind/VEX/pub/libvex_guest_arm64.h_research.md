# Research: sources/valgrind/VEX/pub/libvex_guest_arm64.h

## Purpose
`libvex_guest_arm64.h` defines LibVEX's public AArch64 guest CPU state layout and helper APIs for initialization, NZCV flag handling, FPSR handling, and fallback LL/SC state.

## Important APIs/data structures
`VexGuestARM64State` contains event-check fields, integer registers `guest_X0` through `guest_X30`, `guest_XSP`, `guest_PC`, lazy NZCV condition-code fields, thread register `guest_TPIDR_EL0`, SIMD/FP registers `guest_Q0` through `guest_Q31`, sticky FPSR QC representation `guest_QCFLAG`, `guest_EMNOTE`, cache-maintenance pseudo-registers `guest_CMSTART` and `guest_CMLEN`, `guest_NRADDR`, full `guest_FPCR`, fallback LL/SC fields `guest_LLSC_SIZE`, `guest_LLSC_ADDR`, `guest_LLSC_DATA_LO64`, `guest_LLSC_DATA_HI64`, and syscall class state. LP64 builds assert 16-byte size alignment.

Public helpers are `LibVEX_GuestARM64_initialise`, `LibVEX_GuestARM64_get_nzcv`, `LibVEX_GuestARM64_put_nzcv_c`, `LibVEX_GuestARM64_get_fpsr`, and `LibVEX_GuestARM64_set_fpsr`.

## Control flow
Generated code updates fields directly by fixed offset. NZCV is represented lazily and reconstructed only when needed. FPSR support is intentionally limited to QC through `guest_QCFLAG`, while FPCR stores the full guest-written value but emulation observes primarily rounding bits. Fallback LL/SC fields preserve transaction address, size, and original data for synthesized exclusive access behavior.

## Dependencies
The header includes `libvex_basictypes.h`. ARM64 hardware capability and cache-line controls are configured through `libvex.h`'s `VexArchInfo` and ARM64 `VEX_HWCAPS_ARM64_*` macros, while detailed sysreg masks live in `libvex_guest_arm64_sysregs.h`.

## Integration points
This layout is selected for `VexArchARM64`. `VexGuestLayout` should map SP to `guest_XSP`, FP to `guest_X29`, and IP to `guest_PC`. `VexAbiInfo.guest__use_fallback_LLSC` and `VexArchInfo.arm64_requires_fallback_LLSC` integrate with the fallback LL/SC fields. The generated-code convention in `libvex.h` states ARM64 host code uses `r21` as the guest-state pointer.

## Risks
Changing field order or alignment breaks generated offsets. FPSR is not a full architectural model; code expecting all FPSR bits to affect emulation may be disappointed. LL/SC fallback fields require careful zeroing and size discipline, especially for 16-byte transactions. FPCR stores unconstrained values, but the translator only honors selected bits.

## Test/build signals
The LP64 `_Static_assert` checks 16-byte size alignment. Runtime signals include default initialization, NZCV get/carry-put tests, FPSR QC round-trip tests, FPCR rounding-mode behavior, and LL/SC fallback tests for sizes 1, 2, 4, 8, and 16.

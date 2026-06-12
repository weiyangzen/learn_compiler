# Research: sources/valgrind/VEX/pub/libvex_guest_ppc64.h

## Purpose
`libvex_guest_ppc64.h` defines LibVEX's public PPC64 guest CPU state layout, including ABI-oriented register notes, and helper APIs for CR/XER conversion.

## Important APIs/data structures
`VEX_GUEST_PPC64_REDIR_STACK_SIZE` defines the hidden redirection stack size. `VexGuestPPC64State` contains event-check fields, 32 64-bit GPRs, 64 128-bit VSR registers, `guest_CIA`, `guest_LR`, `guest_CTR`, split XER fields, split CR fields, FP rounding and condition fields, `guest_VRSAVE`, `guest_VSCR`, `guest_EMNOTE`, cache-maintenance fields, `guest_NRADDR`, `guest_NRADDR_GPR2`, redirection stack fields, `guest_SPRG3_RO`, transactional-memory and priority/control registers, optional ISA 3.1 accumulator storage, and `guest_syscall_flag`.

Public helpers are `LibVEX_GuestPPC64_initialise`, `LibVEX_GuestPPC64_put_CR`, `LibVEX_GuestPPC64_get_CR`, `LibVEX_GuestPPC64_put_XER`, and `LibVEX_GuestPPC64_get_XER`. CR and XER are still 32-bit architectural values.

## Control flow
Translations operate on fixed offsets in the state structure. CR/XER helper functions convert between native 32-bit words and decomposed byte fields. The hidden redirection stack supports LR/R2 save/restore for function interception and wrapping. VSR storage unifies floating-point, vector, and VSX register views.

## Dependencies
The header includes `libvex_basictypes.h`. It integrates with PPC64 hardware capability macros in `libvex.h`, PPC ABI fields such as stack red zone and function descriptor handling, and PPC cache-line metadata in `VexArchInfo`.

## Integration points
This layout is selected for `VexArchPPC64`. PPC64 generated code conventions in `libvex.h` use `r31` as guest-state pointer and return via the link register on PPC hosts. ABI comments in this header help explain caller/callee-saved expectations for Valgrind integration and instrumentation.

## Risks
VSRs and shadows must be 16-byte aligned. CR/XER split storage is not interchangeable with raw native words. The redirection stack is a bounded internal mechanism and can overflow or underflow. Accumulator storage has historical notes about logical overlay with VSRs, so future ISA changes could require careful compatibility work.

## Test/build signals
The LP64 `_Static_assert` verifies 16-byte total size alignment. Runtime signals include initialization, CR/XER round trips, VSR and accumulator access tests, function-interception redirection stack tests, and translations under PPC64 capability combinations such as VMX, VSX, DFP, ISA 3.0/3.1, and SCV.

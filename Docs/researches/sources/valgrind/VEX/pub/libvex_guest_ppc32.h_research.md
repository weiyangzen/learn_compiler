# Research: sources/valgrind/VEX/pub/libvex_guest_ppc32.h

## Purpose
`libvex_guest_ppc32.h` defines LibVEX's public PPC32 guest CPU state layout and helper APIs for initialization and native CR/XER conversion.

## Important APIs/data structures
`VEX_GUEST_PPC32_REDIR_STACK_SIZE` defines the hidden redirection stack size. `VexGuestPPC32State` contains event-check fields, 32 GPRs, 64 128-bit VSR registers, instruction address `guest_CIA`, link/count registers, split XER fields, split CR fields, binary and decimal FP rounding fields, FP condition code, `guest_VRSAVE`, `guest_VSCR`, `guest_EMNOTE`, cache-maintenance fields `guest_CMSTART` and `guest_CMLEN`, `guest_NRADDR`, AIX-specific `guest_NRADDR_GPR2`, redirection stack fields, `guest_SPRG3_RO`, transactional-memory registers, priority/control registers, ISA 3.1 accumulator storage, and `guest_syscall_flag`.

Public helpers are `LibVEX_GuestPPC32_initialise`, `LibVEX_GuestPPC32_put_CR`, `LibVEX_GuestPPC32_get_CR`, `LibVEX_GuestPPC32_put_XER`, and `LibVEX_GuestPPC32_get_XER`.

## Control flow
Generated code uses fixed offsets and stores CR/XER as decomposed byte fields. The helper functions convert between native 32-bit CR/XER words and this decomposed representation. Redirection stack fields support hidden save/restore behavior for function interception and wrapping.

## Dependencies
The header includes `libvex_basictypes.h`. It integrates with PPC32 hardware capability macros in `libvex.h`, especially floating-point, VMX, VSX, DFP, and ISA 2.07/3.0/3.1 flags, and with `VexAbiInfo` PPC red-zone policy.

## Integration points
This layout is selected for `VexArchPPC32`. `VexGuestLayout` maps SP to `guest_GPR1`, FP conventionally to `guest_GPR31` or platform-specific frame usage, and IP to `guest_CIA`. `libvex.h` PPC host conventions use `r31` as guest-state pointer on PPC hosts. AIX-specific fields connect to redirection and thread-register handling.

## Risks
The VSR area and shadows must be 16-byte aligned; violating that can break vector operations. CR/XER decomposition is easy to corrupt if code writes native words directly into fields. Some comments note PPC32 ISA 3.1 accumulator storage is defined even though not technically supported in 32-bit mode. Redirection-stack overflow/underflow ties into emulation notes and needs bounds discipline.

## Test/build signals
The `_Static_assert` verifies 16-byte total size alignment. Runtime signals include initialization tests, CR and XER get/put round trips, vector/VSR alignment tests, redirection stack behavior, and translation tests gated by PPC hardware capability combinations.

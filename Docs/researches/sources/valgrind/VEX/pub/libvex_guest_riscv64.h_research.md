# Research: sources/valgrind/VEX/pub/libvex_guest_riscv64.h

## Purpose
`libvex_guest_riscv64.h` defines LibVEX's public RISC-V 64-bit guest CPU state layout and initialization API.

## Important APIs/data structures
`VexGuestRISCV64State` contains event-check fields, integer registers `guest_x0` through `guest_x31`, `guest_pc`, floating-point registers `guest_f0` through `guest_f31`, `guest_fcsr`, `guest_EMNOTE`, cache-maintenance fields `guest_CMSTART` and `guest_CMLEN`, `guest_NRADDR`, and fallback LL/SC fields `guest_LLSC_SIZE`, `guest_LLSC_ADDR`, and `guest_LLSC_DATA`.

The public function is `LibVEX_GuestRISCV64_initialise`.

## Control flow
Generated code reads and writes this layout by fixed offset. `guest_x0` represents the architectural zero register. Floating-point status is carried in `guest_fcsr`. Fallback LL/SC state records transaction size, address, and original sign-extended data when synthesized atomic behavior is needed.

## Dependencies
The header includes `libvex_basictypes.h`. It is connected to `VexArchRISCV64` in `libvex.h`, whose generated-code notes state that RISC-V host code enters with `x8/s0` pointing to guest state plus 2048 for efficient signed-offset addressing.

## Integration points
This layout is selected for `VexArchRISCV64`. `VexGuestLayout` should map SP to `guest_x2`, FP to `guest_x8`, and IP to `guest_pc`. The common pseudo-registers integrate with translation invalidation and redirection handling from `libvex.h`.

## Risks
The header does not define an explicit `_Static_assert`, so alignment is implied by the layout and comments rather than checked here. `guest_x0` must behave as hardwired zero. The host-entry convention with guest-state pointer plus 2048 is easy to miss when integrating generated RISC-V code. LL/SC fallback only documents sizes 4 or 8 in this state.

## Test/build signals
Build signals include successful inclusion and matching `VexGuestLayout` offsets. Runtime signals include initialization, `x0` zero invariants, FCSR behavior, cache-maintenance pseudo-register handling, and LL/SC fallback tests for 32-bit and 64-bit transactions.

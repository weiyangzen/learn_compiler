# Research: sources/valgrind/VEX/pub/libvex_guest_x86.h

## Purpose
`libvex_guest_x86.h` defines LibVEX's public x86 guest CPU state layout, x86 segment descriptor type, and helper APIs for initialization, EFLAGS conversion, x87 state, and MXCSR handling.

## Important APIs/data structures
`VexGuestX86State` contains event-check fields, integer registers, lazy condition-code fields, direction/ID/AC flag fields, `guest_EIP`, x87 register/tag/rounding/status-top state, SSE rounding state and eight XMM registers, segment selectors, LDT/GDT host pointers, `guest_EMNOTE`, cache-maintenance fields `guest_CMSTART` and `guest_CMLEN`, `guest_NRADDR`, Darwin syscall class state, and padding for 16-byte alignment.

`VexGuestX86SegDescr` models an 8-byte hardware-format segment descriptor. `VEX_GUEST_X86_LDT_NENT` and `VEX_GUEST_X86_GDT_NENT` define descriptor table entry limits. Public helpers are `LibVEX_GuestX86_initialise`, `LibVEX_GuestX86_get_eflags`, `LibVEX_GuestX86_put_eflags`, `LibVEX_GuestX86_put_eflag_c`, `LibVEX_GuestX86_get_x87`, `LibVEX_GuestX86_put_x87`, `LibVEX_GuestX86_get_mxcsr`, and `LibVEX_GuestX86_put_mxcsr`.

## Control flow
Generated code stores condition flags lazily through `guest_CC_*`, not as a monolithic EFLAGS word. Helper calls reconstruct or distribute native EFLAGS. x87 and MXCSR helpers serialize/restore limited supported state and return `VexEmNote` when guest state asks for unsupported exception, precision, flush-to-zero, or denormals-are-zero behavior. Segment use is delegated to helper logic that reads client-provided LDT/GDT tables.

## Dependencies
The header includes `libvex_basictypes.h` and `libvex_emnote.h`. It is tied to `VexArchX86`, x86 hardware capability macros in `libvex.h`, and the common pseudo-register requirements from `libvex.h`.

## Integration points
This layout is selected for `VexArchX86`. Clients that need segment translation must populate `guest_LDT` and `guest_GDT` with arrays of `VexGuestX86SegDescr` and keep them stable during a superblock. `VexGuestLayout` maps SP to `guest_ESP`, FP to `guest_EBP`, and IP to `guest_EIP`.

## Risks
x86 subregister offsets depend on host endianness and are intentionally not defined here. The x87 model is simplified around 64-bit registers, tags, top pointer, and selected control/status bits. Segment table pointers are host addresses and must not exceed the declared entry counts. Unsupported control-word/MXCSR states are warnings, not exact hardware emulation.

## Test/build signals
The `_Static_assert` checks 16-byte total size alignment. Runtime signals include initialization to default FPU/SSE control state, EFLAGS round trips, carry update tests, x87 save/restore buffer tests, MXCSR get/put tests with expected `VexEmNote` results, and segment descriptor lookup tests respecting table limits.

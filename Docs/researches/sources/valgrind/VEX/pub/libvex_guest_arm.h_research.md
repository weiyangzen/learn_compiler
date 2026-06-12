# Research: sources/valgrind/VEX/pub/libvex_guest_arm.h

## Purpose
`libvex_guest_arm.h` defines LibVEX's public ARM 32-bit guest CPU state layout and basic helper APIs for initialization and CPSR reconstruction.

## Important APIs/data structures
`VexGuestARMState` contains event-check fields, integer registers `guest_R0` through `guest_R14`, encoded program counter/state `guest_R15T`, lazy NZCV condition-code fields, sticky saturation `guest_QFLAG32`, GE flag fields, `guest_EMNOTE`, cache-maintenance pseudo-registers `guest_CMSTART` and `guest_CMLEN`, redirection pseudo-register `guest_NRADDR`, VFP registers `guest_D0` through `guest_D31`, `guest_FPSCR`, thread registers `guest_TPIDRURO` and `guest_TPIDRURW`, and Thumb IT block state `guest_ITSTATE`.

Public helpers are `LibVEX_GuestARM_initialise` and `LibVEX_GuestARM_get_cpsr`. A static assertion enforces 16-byte total size alignment.

## Control flow
Generated code uses `guest_R15T` to carry both the instruction address and ARM/Thumb state. Condition flags are not stored as a native CPSR word during execution; they are represented by a four-word thunk plus Q/GE fields and reconstructed by `LibVEX_GuestARM_get_cpsr`. IT block execution advances through byte lanes in `guest_ITSTATE`.

## Dependencies
The header includes only `libvex_basictypes.h`. It relies on `libvex.h` conventions for `guest_EMNOTE`, `guest_CMSTART`, `guest_CMLEN`, `guest_NRADDR`, and 16-byte guest-state alignment.

## Integration points
This layout is selected for `VexArchARM`. `libvex.h` hardware capability bits such as ARM architecture level, VFP, VFP2/VFP3, and NEON influence whether decoders and generated IR use the VFP/NEON fields. The documented host convention says ARM host generated code uses `r8` as the guest-state pointer.

## Risks
Incorrect handling of `guest_R15T` can confuse ARM/Thumb mode and alignment. `guest_ITSTATE` has a compact encoding whose invariants matter for correct conditional Thumb execution. VFP register alignment is explicitly required. CPSR reconstruction depends on lazy condition-code state being kept coherent.

## Test/build signals
The `_Static_assert` verifies 16-byte size alignment. Runtime signals include initialization producing a coherent default state, CPSR helper tests for NZCV/Q/GE reconstruction, ARM/Thumb transition tests through `guest_R15T`, and Thumb IT block tests that consume `guest_ITSTATE` correctly.

# Research: sources/valgrind/VEX/pub/libvex_guest_amd64.h

## Purpose
`libvex_guest_amd64.h` defines LibVEX's public memory layout for an AMD64 guest CPU state and helper APIs for initializing and converting selected native state such as RFLAGS and FXSAVE/FXRSTOR data.

## Important APIs/data structures
`VexGuestAMD64State` contains event-check fields, 16 general-purpose registers, lazy condition-code fields `guest_CC_OP`, `guest_CC_DEP1`, `guest_CC_DEP2`, `guest_CC_NDEP`, direction/AC/ID flag fields, `guest_RIP`, TLS segment constants `guest_FS_CONST` and `guest_GS_CONST`, `guest_TLSBASE`, 17 `U256` YMM registers including fake `guest_YMM16`, x87 state fields, SSE rounding state, `guest_EMNOTE`, pseudo-registers `guest_CMSTART`, `guest_CMLEN`, `guest_NRADDR`, and syscall class state. The struct has a 16-byte size static assertion on LP64 hosts.

Public helper functions are `LibVEX_GuestAMD64_initialise`, `LibVEX_GuestAMD64_get_rflags`, `LibVEX_GuestAMD64_put_rflags`, `LibVEX_GuestAMD64_put_rflag_c`, `LibVEX_GuestAMD64_fxsave`, and `LibVEX_GuestAMD64_fxrstor`.

## Control flow
Clients initialize a fresh state with `LibVEX_GuestAMD64_initialise`, then VEX-generated code reads and writes fields directly by fixed offset. Native RFLAGS are not stored as one field; helper calls reconstruct or distribute them through the lazy condition-code and flag fields. FXSAVE/FXRSTOR helpers serialize or restore floating-point/SIMD state and can return `VexEmNote` for unsupported restored settings.

## Dependencies
The header includes `libvex_basictypes.h` for fixed-width and vector storage and `libvex_emnote.h` for restore warnings. It relies on the top-level `libvex.h` guest-state alignment and pseudo-register requirements.

## Integration points
This layout is selected when `VexArchAMD64` is the guest architecture. `VexGuestLayout` instances and instrumentation code use its offsets for SP (`guest_RSP`), FP (`guest_RBP`), and IP (`guest_RIP`). `VexAbiInfo` fields for AMD64 segment constants and misalignment signal behavior directly affect translation semantics for this guest state.

## Risks
The offset comments include dense ABI knowledge and the state is consumed by generated code, so field reordering is high risk. Segment-constant hacks are platform-sensitive; wrong `FS`/`GS` assumptions break TLS. YMM registers must remain consecutive for helpers that treat them as an array. Restoring unsupported FP/SSE settings may produce emulation notes rather than exact hardware behavior.

## Test/build signals
The LP64 `_Static_assert` checks 16-byte size alignment. Useful runtime signals include successful initialization to default FP mode, round-tripping supported RFLAGS through get/put helpers, correct carry update through `put_rflag_c`, and FXSAVE/FXRSTOR tests that return expected `VexEmNote` values for unsupported control states.

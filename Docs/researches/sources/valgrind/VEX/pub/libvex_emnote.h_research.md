# Research: sources/valgrind/VEX/pub/libvex_emnote.h

## Purpose
`libvex_emnote.h` defines emulation warning and failure notes that generated VEX code can pass back to Valgrind through the guest state. It standardizes how partially supported or unsupported emulation behavior is reported.

## Important APIs/data structures
The central type is `VexEmNote`. It starts with `EmNote_NONE`, includes x86 warnings for x87/SSE exception masking, x87 precision, `mxcsr` flush/denormal modes, and AC flag handling, PPC warnings for FP exceptions and PPC64 redirection stack overflow/underflow, and s390x warnings/failures for unsupported instruction controls or unavailable facilities. `EmNote_NUMBER` terminates the enum. `LibVEX_EmNote_string(VexEmNote)` returns a short textual description.

## Control flow
Guest translations can return to the dispatcher with a trace code indicating emulation warning or failure. At that point, the guest state's `guest_EMNOTE` pseudo-register contains a `VexEmNote` value. The value is only meaningful at the warning/failure jump and is not a persistent status field.

## Dependencies
This header includes `libvex_basictypes.h` for `HChar` and other basic public types. It depends on each guest-state header providing a 32-bit `guest_EMNOTE` pseudo-register, as required by the comment contract.

## Integration points
`libvex_guest_x86.h`, `libvex_guest_amd64.h`, `libvex_guest_mips64.h`, and other guest headers include or define storage for `guest_EMNOTE`. x86 and AMD64 state restore helpers return `VexEmNote` when control-word or FP/SSE state restoration exposes unsupported emulation. The dispatcher and Valgrind core use the note to classify warnings and failures after VEX-generated code exits.

## Risks
The enum is an ABI-like set of numeric values; reordering can break code that stores or interprets notes numerically. Clients must not read stale `guest_EMNOTE` values outside an emulation warning/failure exit. Adding new notes requires synchronized updates to `LibVEX_EmNote_string` and any dispatcher-side handling.

## Test/build signals
Build signals are successful inclusion from guest headers and the implementation of `LibVEX_EmNote_string` covering all enum values. Runtime test signals include expected notes for unsupported x87/SSE/PPC/s390x cases and no false warning when state remains in the supported subset.

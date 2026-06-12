# Research: sources/valgrind/VEX/pub/libvex_guest_arm64_sysregs.h

## Purpose
`libvex_guest_arm64_sysregs.h` defines ARM64 system-register field shifts, supported field values, and helper macros for extracting, clamping, and masking feature-register fields.

## Important APIs/data structures
The header contains macro constants for fields in `ID_AA64ISAR0_EL1`, `ID_AA64ISAR1_EL1`, `ID_AA64PFR0_EL1`, and `ID_AA64MMFR1_EL1`. Supported-value macros cover FHM, DP, SM3/SM4, SHA3, RDM, atomics, I8MM, BF16, DPB variants, FP/AdvSIMD half-precision states, and absent FP/AdvSIMD encodings.

Utility macros are `SYSTEM_REGISTER_FIELD(val, shift)`, `CLAMP_REGISTER_FIELD_INPLACE(val, shift, limit)`, `MAKE_SYSTEM_REGISTER_MASK_FIELD(shift)`, and `MASK_SYSTEM_REGISTER_FIELDS(val, mask)`.

## Control flow
There is no function-level control flow. The main behavior is macro expansion: callers extract a 4-bit field, clamp fields in place when the host advertises a level beyond what VEX supports, build masks for supported fields, and clear unsupported fields from register values.

## Dependencies
This header does not include `libvex_basictypes.h`, but `CLAMP_REGISTER_FIELD_INPLACE` casts to `ULong`; callers must include a header that defines `ULong` first. It is conceptually paired with ARM64 capability bits in `libvex.h` and state in `libvex_guest_arm64.h`.

## Integration points
Valgrind startup uses these definitions when reading ARM64 system registers to determine hardware capabilities. The translator can also use them to present masked feature-register values to guest code so unsupported feature levels are not exposed as available.

## Risks
The macros mutate their `val` argument and may evaluate it as an lvalue, so callers must avoid expressions with side effects. Feature fields are 4-bit nibbles; using the macros for wider fields would be wrong. Since this header lacks its own basic-types include, include order matters. Incorrect supported-value constants can either hide valid instructions or expose unsupported ones.

## Test/build signals
Build signals include successful inclusion after `libvex_basictypes.h` or another `ULong` provider. Unit-style signals include extracting known nibbles, clamping values above a limit while leaving lower values unchanged, and applying masks that preserve only intended system-register fields.

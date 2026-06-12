# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/typesizes.h
## Purpose
Centralizes the concrete underlying C types used by `bits/types.h` for this Linux common ABI.

## Important APIs/Data Structures
The macros named `__*_T_TYPE` are the contract, especially inode, offset, clock, time, pid, uid/gid, and file-count widths.
Notable symbols/macros detected in this file:
- `_BITS_TYPESIZES_H`
- `__DEV_T_TYPE`
- `__UID_T_TYPE`
- `__GID_T_TYPE`
- `__INO_T_TYPE`
- `__INO64_T_TYPE`
- `__MODE_T_TYPE`
- `__NLINK_T_TYPE`
- `__OFF_T_TYPE`
- `__OFF64_T_TYPE`
- `__PID_T_TYPE`
- `__RLIM_T_TYPE`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- No direct include dependencies are visible in this source; it is driven by macro inclusion context.

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.

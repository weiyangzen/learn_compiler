# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/types.h
## Purpose
Defines uClibc internal scalar typedefs that back public POSIX and Linux ABI types.

## Important APIs/Data Structures
Important typedefs include `__dev_t`, `__uid_t`, `__gid_t`, `__ino_t`, `__off_t`, `__time_t`, `__ssize_t`, `__socklen_t`, and fixed-width integer helpers.
Notable symbols/macros detected in this file:
- `__u_char`
- `__u_short`
- `__u_int`
- `__u_long`
- `__int8_t`
- `__uint8_t`
- `__int16_t`
- `__uint16_t`
- `__int32_t`
- `__uint32_t`
- `__int64_t`
- `__uint64_t`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `features.h`
- `bits/wordsize.h`
- `bits/kernel_types.h`
- `bits/typesizes.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.

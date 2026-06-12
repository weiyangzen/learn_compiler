# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/typesizes.h

## Purpose
Provides SPARC64 libc internal `<bits/typesizes.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `_BITS_TYPESIZES_H=1`, `__DEV_T_TYPE=__UQUAD_TYPE`, `__UID_T_TYPE=__U32_TYPE`, `__GID_T_TYPE=__U32_TYPE`, `__INO_T_TYPE=__ULONGWORD_TYPE`, `__INO64_T_TYPE=__UQUAD_TYPE`, `__MODE_T_TYPE=__U32_TYPE`, `__NLINK_T_TYPE=__U32_TYPE`, `__OFF_T_TYPE=__SLONGWORD_TYPE`, `__OFF64_T_TYPE=__SQUAD_TYPE`, `__PID_T_TYPE=__S32_TYPE`, `__RLIM_T_TYPE=__ULONGWORD_TYPE`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.

# Research: sources/newlib-cygwin/newlib/libc/machine/spu/posix_memalign_ea.c

## Purpose
Implements `posix_memalign_ea`, which allocates aligned effective-address memory and reports the allocated EA pointer through the caller-provided result slot.

## Important APIs/Data Structures
Defines function(s) `posix_memalign_ea`. Includes `stddef.h`, `sys/syscall.h`, `ea_internal.h`, `ea.h`. Argument records include none visible. Service constants and helpers include `JSRE_LIBEA_SIGNALCODE`, `SPE_LIBEA_POSIX_MEMALIGN`, `COMPAT_EA_ALIAS`, `posix_memalign_ea`, `__send_to_ppe`.

## Control Flow
The function builds a padded argument block containing scalar values and EA pointers, invokes `__send_to_ppe` with the appropriate JSRE/SPE operation code, converts raw integer return values back to local or EA pointer types where needed, and returns the POSIX-like status or pointer.

## Dependencies
Depends on `ea_internal.h`, `<ea.h>`, service opcodes for JSRE libea or POSIX1 calls, and helper macros that preserve EA pointer width across 32-bit and 64-bit modes.

## Integration Points
Integrates the public `posix_memalign_ea` API with host-side allocation, mapping, or file-descriptor services while allowing SPU code to keep buffers in EA space.

## Risks
Risks include pointer-width conversion errors, padded-struct ABI drift, partial I/O behavior at cacheline or service-size boundaries, and errno/status translation mismatches.

## Test/Build Signals
Build signals are successful EA-enabled SPU compilation and compatibility alias emission. Runtime signals are allocation/map lifecycle tests, invalid-argument tests, and short-read/write behavior against PPE-side descriptors.

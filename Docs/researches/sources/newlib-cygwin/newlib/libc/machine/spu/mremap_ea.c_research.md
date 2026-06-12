# Research: sources/newlib-cygwin/newlib/libc/machine/spu/mremap_ea.c

## Purpose
Implements `mremap_ea`, which remaps an existing effective-address mapping through the SPU POSIX-like service.

## Important APIs/Data Structures
Defines function(s) `mremap_ea`. Includes `stddef.h`, `errno.h`, `sys/mman.h`, `ea_internal.h`, `ea.h`. Argument records include none visible. Service constants and helpers include `COMPAT_EA_ALIAS`, `mremap_ea`, `mremap_eaddr`, `munmap_eaddr`.

## Control Flow
The function builds a padded argument block containing scalar values and EA pointers, invokes `__send_to_ppe` with the appropriate JSRE/SPE operation code, converts raw integer return values back to local or EA pointer types where needed, and returns the POSIX-like status or pointer.

## Dependencies
Depends on `ea_internal.h`, `<ea.h>`, service opcodes for JSRE libea or POSIX1 calls, and helper macros that preserve EA pointer width across 32-bit and 64-bit modes.

## Integration Points
Integrates the public `mremap_ea` API with host-side allocation, mapping, or file-descriptor services while allowing SPU code to keep buffers in EA space.

## Risks
Risks include pointer-width conversion errors, padded-struct ABI drift, partial I/O behavior at cacheline or service-size boundaries, and errno/status translation mismatches.

## Test/Build Signals
Build signals are successful EA-enabled SPU compilation and compatibility alias emission. Runtime signals are allocation/map lifecycle tests, invalid-argument tests, and short-read/write behavior against PPE-side descriptors.

# Research: sources/newlib-cygwin/newlib/libc/machine/spu/perror.c

## Purpose
Implements SPU `perror` reporting so errno diagnostics can be emitted through the SPU/PPE stdio path.

## Important APIs/Data Structures
Defines function(s) `perror`. Includes `stdio.h`, `errno.h`, `c99ppe.h`. Service constants/calls visible in the file include `SPE_C99_SIGNALCODE`, `SPE_C99_PERROR`, `perror`, `__send_to_ppe`. Local argument records include none visible.

## Control Flow
The wrapper validates or packages its arguments, often in a padded structure matching the PPE decoder, calls a lower-level primitive or `__send_to_ppe`, then converts the returned integer/handle/status into the libc return contract.

## Dependencies
Depends on newlib stdio/reentrancy definitions, `c99ppe.h` service codes where present, and SPU/PPE service dispatch for operations that cannot be completed entirely in local store.

## Integration Points
Provides the SPU machine implementation for `perror` in the libc archive and cooperates with related wrappers that share FILE handles represented by PPE-side descriptors.

## Risks
Risks include argument-structure padding drift, errno/EOF translation mistakes, FILE handle lifetime mismatches, and divergence from generic libc semantics for edge cases.

## Test/Build Signals
Build signals are successful SPU compilation and resolution of helper symbols. Runtime signals are libc stdio tests for return values, EOF/error flags, handle validity, and PPE-side syscall behavior.

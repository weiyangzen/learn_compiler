# Research: sources/uclibc-ng/libc/sysdeps/linux/common/internal-signals.h
## Purpose
Defines libc-internal signal helper macros used around cancellation, fork, and thread-sensitive operations.

## Important APIs/Data Structures
The APIs wrap signal set manipulation and reserved internal signal knowledge without exposing public signal ABI.
Notable symbols/macros detected in this file:
- `__is_internal_signal`
- `__clear_internal_signals`
- `__libc_signal_block_all`
- `__libc_signal_block_app`
- `__libc_signal_restore_set`
- `xid_command`
- `SIGCANCEL`
- `SIGTIMER`
- `SIGSETXID`
- `SIGALL_SET`

## Control Flow
The file is consumed by preprocessing: linear definitions select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `signal.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Threaded builds depend on weak pthread and cancellation behavior staying consistent with no-thread builds.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.

# Research: sources/newlib-cygwin/newlib/libc/stdlib/arc4random.h

## Purpose
`arc4random.h` supplies the port-customization layer and default storage/locking helpers used by `arc4random.c`.

## Important APIs/Data Structures
It defines default `_ARC4_LOCK_INIT`, `_ARC4_LOCK`, and `_ARC4_UNLOCK` macros, optional static `_arc4random_data` holding `struct _rs` and `struct _rsx`, and inline helpers `_getentropy_fail`, `_rs_allocate`, and `_rs_forkdetect`.

## Control Flow
The header includes machine overrides first. If lock macros are not overridden, it creates a static mutex and maps lock/unlock macros to `sys/lock.h`. If data storage is not overridden, it defines static storage. Failure, allocation, and fork-detection helpers either invoke port macros or use defaults: raise `SIGKILL`, point at static storage, and do nothing for fork detection.

## Dependencies
It depends on `machine/_arc4random.h`, `sys/lock.h`, `signal.h`, and the prior declarations of `struct _rs` and `struct _rsx` from `arc4random.c`.

## Integration Points
This header is included inside `arc4random.c` after the core state structs are declared, giving targets a narrow customization point without forking the ChaCha generator logic.

## Risks
Because the header defines storage and inline functions, include order matters. Port overrides must assign both `rs` and `rsx` correctly and implement fork detection if static state survives forks. Default failure policy terminates the process.

## Test/Build Signals
Build signals are successful compilation with default hooks and with target-provided `_ARC4RANDOM_*` overrides. Runtime signals include proper locking and state allocation before random bytes are generated.

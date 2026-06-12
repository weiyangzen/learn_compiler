# Research: sources/newlib-cygwin/newlib/libc/include/sys/sched.h

## Purpose
This header defines POSIX scheduling policy constants and `struct sched_param`. It gives process and thread scheduling APIs a common parameter structure without declaring the scheduling functions themselves.

## Important APIs/Data Structures
Constants include `SCHED_OTHER`, `SCHED_FIFO`, `SCHED_RR`, optionally `SCHED_SPORADIC`, and GNU-visible `SCHED_IDLE`, `SCHED_BATCH`, and `SCHED_RESET_ON_FORK`. `struct sched_param` always has `sched_priority` and conditionally includes sporadic server low priority, replenishment period, initial budget, and max replenishment fields.

## Control Flow
Preprocessor branches adjust `SCHED_OTHER` for Cygwin, expose sporadic server fields when POSIX sporadic macros are present, and expose GNU scheduling extensions under `__GNU_VISIBLE`.

## Dependencies
It includes `sys/_timespec.h` because sporadic server fields use `struct timespec`. It relies on `__GNU_VISIBLE` being defined before use through the feature header chain.

## Integration Points
`pthread` scheduling, `sched_*` functions, and real-time extensions use `struct sched_param`. Cygwin and GNU compatibility code depend on the platform-specific policy numbers.

## Risks
Policy numeric values are ABI-visible and target-sensitive. Sporadic fields change the size of `struct sched_param` when feature macros differ, so implementation and application builds must agree.

## Test/Build Signals
Compile tests should verify `struct sched_param` layout under baseline, GNU, and sporadic-server configurations. Runtime scheduling tests should confirm policy constants match implementation support and error behavior for unsupported policies.

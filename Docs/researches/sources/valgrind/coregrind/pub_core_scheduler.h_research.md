# Research: sources/valgrind/coregrind/pub_core_scheduler.h

## Purpose
Declares the central thread scheduler and Big Lock coordination APIs.

## Important APIs/Data Structures
Exports thread allocation/exit, syscall wakeups, thread nuking, Big Lock acquire/release variants, yield, `VG_(scheduler)`, two-phase initialization, vgdb poll controls, stats, `VG_(in_generated_code)`, and general sanity checks.

## Control Flow
Startup initializes scheduler state and the root thread. Running threads enter the scheduler, acquire/release the Big Lock around execution or blocking, and return with `VgSchedReturnCode` outcomes.

## Dependencies
Includes `pub_core_basics.h` and `pub_core_threadstate.h`.

## Integration Points
Coordinates dispatcher, syswrap, signals, gdbserver polling, thread state, shutdown, and sanity checking.

## Risks
Big Lock ownership rules are strict; touching shared state after release can race another thread. Killing threads requires later reaping. `in_generated_code` affects fault classification.

## Test/Build Signals
Threading tests should cover scheduler init, blocking syscall wakeups, yield, lock ownership, thread exit/reap, vgdb polling controls, and generated-code fault handling.

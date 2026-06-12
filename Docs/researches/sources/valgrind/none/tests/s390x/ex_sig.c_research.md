# Research: sources/valgrind/none/tests/s390x/ex_sig.c

## Purpose
`ex_sig.c` checks `EX` handling when a signal interrupts an infinite execute loop and the handler itself uses `EX`.

## Important APIs/Data Structures
The key routines are `handle_SIG` and `main`. Global `source` and `target` buffers provide visible copy results.

## Control Flow
`main` installs a `SIGALRM` handler, arms an alarm, and enters an infinite loop executing an `EX` over an `mvc` template. The signal handler executes its own `EX` copy into a local buffer, rearms the alarm once, and on the second signal prints `target` and exits.

## Dependencies
It uses POSIX signals/alarm, standard C headers, and s390x inline assembly. It includes `ucontext.h`, though the handler does not inspect context.

## Integration Points
This test stresses Valgrind signal delivery and execute-instruction bookkeeping while execution is inside an `EX` loop.

## Risks
Signal timing is inherently asynchronous. The handler exits with status 1 on its second invocation, so harness expectations must account for the intentional nonzero path if configured that way.

## Test/Build Signals
Expected signal is printed target content after alarms fire, not normal fallthrough from `main`. Build requires s390x and POSIX signal support.

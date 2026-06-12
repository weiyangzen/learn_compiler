# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/tpp.c

## Purpose
Bridges NPTL with uClibc runtime services such as cancellation, unwinding, priority-protection bookkeeping, TCB offsets, or libc symbol naming.

## Important APIs/data structures
Functions present: `__init_sched_fifo_prio`, `__pthread_tpp_change_priority`, `__pthread_current_priority. Visible types/structures: pthread`, `priority_protection_data`, `sched_param`.

## Control flow
Runtime glue is mostly include-time or lazy-binding flow: it aliases names, loads unwind functions as needed, or updates per-thread bookkeeping before returning to the caller.

## Dependencies
Local includes/dependencies: `assert.h`, `atomic.h`, `errno.h`, `pthreadP.h`, `sched.h`, `stdlib.h`, `uClibc-glue.h`.

## Integration points
Connects NPTL code to uClibc symbol names, libgcc unwinding, cancellation wrappers, and scheduler/priority-protection internals.

## Risks
Lazy unwind/cancellation glue must remain async-cancel and shared-library safe; missing symbols surface only in exception or cancellation paths.

## Test/build signals
Build signal is successful preprocessing/compilation of this 171-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.

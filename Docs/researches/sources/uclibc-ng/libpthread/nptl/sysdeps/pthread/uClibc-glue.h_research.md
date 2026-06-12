# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/uClibc-glue.h

## Purpose
Bridges NPTL with uClibc runtime services such as cancellation, unwinding, priority-protection bookkeeping, TCB offsets, or libc symbol naming.

## Important APIs/data structures
Key macros/constants: `_UCLIBC_GLUE_H`, `__GLIBC_HAVE_LONG_LONG`, `__getpagesize`, `__sched_get_priority_max`, `__sched_get_priority_min`, `__sched_getscheduler`, `__sched_setscheduler`, `__sched_getparam`, `__getpid`, `__gettimeofday`, `__poll`, `__sysctl`.

## Control flow
Runtime glue is mostly include-time or lazy-binding flow: it aliases names, loads unwind functions as needed, or updates per-thread bookkeeping before returning to the caller.

## Dependencies
Local includes/dependencies: `features.h`, `sys/cdefs.h`, `bits/uClibc_page.h`, `bits/kernel-features.h`.

## Integration points
Connects NPTL code to uClibc symbol names, libgcc unwinding, cancellation wrappers, and scheduler/priority-protection internals.

## Risks
Lazy unwind/cancellation glue must remain async-cancel and shared-library safe; missing symbols surface only in exception or cancellation paths.

## Test/build signals
Build signal is successful preprocessing/compilation of this 42-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.

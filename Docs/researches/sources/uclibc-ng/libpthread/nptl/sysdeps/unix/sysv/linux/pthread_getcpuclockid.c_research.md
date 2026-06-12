# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/pthread_getcpuclockid.c

## Purpose
Documents architecture-specific NPTL support in `pthread_getcpuclockid.c`.

## Important APIs/Data Structures
Exposes/implements `pthread_getcpuclockid`. Key macros/constants include `CPUCLOCK_PERTHREAD_MASK`, `CPUCLOCK_SCHED`.

## Control Flow
Control is mostly compile-time selection through includes and macros.

## Dependencies
Includes `<errno.h>`, `<pthreadP.h>`, `<sys/time.h>`, `<tls.h>`. Defines or overrides `CPUCLOCK_PERTHREAD_MASK`, `CPUCLOCK_SCHED`.

## Integration Points
Compiled only for the selected target sysdeps path and tied into the pthread/NPTL object list by Makefile fragments.

## Risks
ABI size/layout drift, private-vs-shared futex flag mistakes, and errno convention mismatches are the main risks for this NPTL layer.

## Test/Build Signals
Primary signal is successful target build plus focused NPTL runtime coverage for this API family.

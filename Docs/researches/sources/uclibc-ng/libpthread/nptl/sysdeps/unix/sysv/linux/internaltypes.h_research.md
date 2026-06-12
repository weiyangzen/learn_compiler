# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/internaltypes.h

## Purpose
- Private NPTL data-structure header for pthread attributes, synchronization attributes, barriers, keys, and semaphore internals.

## Important APIs/Data Structures
- Defines `struct pthread_attr`, mutex/cond/rwlock/barrier attribute structs, `struct pthread_key_struct`, `KEY_UNUSED`, `KEY_USABLE`, `RWLOCK_RECURSIVE`, `struct new_sem`, `struct old_sem`, and `pthread_cond_2_0_t`.

## Control Flow
- Header-only internal contracts; libpthread code reads/writes these fields to implement public opaque pthread objects.

## Dependencies
- Depends on `<stdint.h>`, `<sched.h>`, `cpu_set_t`, and public pthread/semaphore ABI headers.

## Integration Points
- Used by pthread attribute APIs, key/destructor logic, rwlock logic, barrier code, and semaphore implementation.

## Risks
- Any mismatch with public opaque sizes or legacy compatibility types is ABI-breaking; key sequence overflow logic must remain correct.

## Test/Build Signals
- Signals include pthread attribute/key/barrier/semaphore tests and ABI layout checks against public `bits/pthreadtypes.h` headers.

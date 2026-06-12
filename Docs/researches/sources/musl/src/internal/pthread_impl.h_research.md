# Research: sources/musl/src/internal/pthread_impl.h

## Purpose

Defines musl's private pthread/thread-pointer ABI, synchronization field overlays, cancellation state, thread-local data hooks, futex wake/wait helpers, and default stack/guard constants.

## Important APIs/Data Structures

Functions and aliases: `__wake`, `__futexwait`.

Data structures: `struct pthread`, `struct __ptcb`, `struct __pthread`, `struct sigaction`, `struct timespec`.

Macros/constants: `_PTHREAD_IMPL_H`, `pthread`, `__SU`, `_a_stacksize`, `_a_guardsize`, `_a_stackaddr`, `_a_detach`, `_a_sched`, `_a_policy`, `_a_prio`, `_m_type`, `_m_lock`, `_m_waiters`, `_m_prev`, `_m_next`, `_m_count`, `_c_shared`, `_c_seq`, and 32 more.

Kernel/syscall identifiers: `SYS_futex`.

## Control Flow

The file is organized around conditional compatibility paths.

## Dependencies

Direct includes: `<pthread.h>`, `<signal.h>`, `<errno.h>`, `<limits.h>`, `<sys/mman.h>`, `"libc.h"`, `"syscall.h"`, `"atomic.h"`, `"futex.h"`, `"pthread_arch.h"`.

Kernel boundary: `SYS_futex`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `__wake` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.

# Research: sources/valgrind/drd/drd_pthread_intercepts.c

## Purpose
`drd_pthread_intercepts.c` is the client-side interception shared object for pthreads, semaphores, barriers, rwlocks, spinlocks, and selected Solaris threading primitives. The code runs on the simulated CPU and emits Valgrind client requests so DRD's core can model synchronization and thread lifecycle.

## Important APIs/Data Structures
Wrapper-generation macros `PTH_FUNC`, `PTH_FUNCS`, and `LIBC_FUNC` create Valgrind redirections for platform-specific sonames and symbol-version suffixes. `DrdSema` is a small mutex/condition semaphore used to coordinate thread-wrapper startup. `DrdPosixThreadArgs` carries the real thread start routine, argument, detach state, and startup semaphore. Helper functions include mutex-type conversion, `DRD_(thread_wrapper)`, `DRD_(set_pthread_id)`, and LinuxThreads detection.

## Control Flow
The constructor checks the threading library and registers the current POSIX thread ID. `pthread_create_intercept` wraps the user start routine with `DRD_(thread_wrapper)`, marks entry/exit from pthread_create, waits until the child has set its pthread ID and joinability, then starts a new segment for the creator. Other wrappers follow a uniform pattern: emit a pre client request, call the original function with `CALL_FN_*`, then emit a post client request with success flags and type information.

## Dependencies
The file depends on system pthread/semaphore headers, Valgrind redirection/original-call macros, `drd_clientreq.h`, configuration feature macros, and platform headers for FreeBSD, Darwin, and Solaris. It intentionally does not include DRD core state headers because communication happens through client requests.

## Integration Points
Every core synchronization module in this subset is driven by requests from this file: mutex, condition, spinlock, barrier, semaphore, rwlock, thread join/detach/cancel, and thread creation. Solaris-specific wrappers also cover libc internal locks and runtime linker bind guard/clear hooks.

## Risks
The wrapper set is highly platform- and ABI-sensitive: symbol names, versioned aliases, mutex internal fields, and sonames must match the target C library. Some wrappers intentionally ignore implementation races, such as pthread_once and pthread_join futex internals. The `sem_post` post-hook cannot fully roll back a failed post because the semaphore core cannot safely restore vector-clock state after the fact. Inlining is required to keep expected stack traces stable.

## Test/Build Signals
Build signals are configuration macros for pthread features, successful shared-object wrapping, and platform conditional compilation. Runtime tests should cover create/join/detach/cancel, every mutex and condition variant, spinlocks, barriers, semaphores, rwlocks, symbol-version aliases, and platform-specific wrappers where available.

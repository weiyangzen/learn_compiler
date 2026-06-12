# Research: sources/newlib-cygwin/winsup/cygwin/include/mqueue.h

## Purpose
Declares POSIX message queue descriptors, attributes, and open/send/receive/timed/notification APIs.

## Important APIs/Data Structures
Important declarations include functions `mq_close`, `mq_getattr`, `mq_notify`, `mq_open`, `mq_receive`, `mq_send`, `mq_setattr`, `mq_timedreceive`, `mq_timedsend`, `mq_unlink`; structs `mq_attr`; typedefs `mqd_t`; and macros/constants none declared. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_MQUEUE_H` guard; then imports `time.h`, `sys/types.h`, `sys/signal.h`, `sys/cdefs.h` before exposing local declarations; conditional blocks gate declarations on `_MQUEUE_H`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `time.h`, `sys/types.h`, `sys/signal.h`, `sys/cdefs.h`.

## Integration Points
Integrates with Cygwin's IPC implementation and exposes POSIX/System V contracts used by applications, libc wrappers, and syscall dispatch code.

## Risks
structure and typedef changes can break ABI or binary compatibility; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; IPC smoke tests should create, query, and remove the relevant object type.

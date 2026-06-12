# Research: sources/musl/include/mqueue.h

## Purpose
Declares POSIX message queue descriptors, attributes, notification, timed send, and receive APIs. The file has 41 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `mqd_t`. Public records/enums include `mq_attr`. Function declarations include `mq_close`, `mq_getattr`, `mq_notify`, `mq_open`, `mq_receive`, `mq_send`, `mq_setattr`, `mq_timedreceive`, `mq_timedsend`, `mq_unlink`, `__REDIR`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `size_t`, `ssize_t`, `pthread_attr_t`, `time_t`, `struct_timespec`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/mqueue.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.

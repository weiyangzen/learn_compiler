# Research: sources/uclibc-ng/include/mqueue.h

## Purpose
Declares POSIX message queue APIs when realtime support is enabled in uClibc-ng.

## Important APIs/Data Structures
Uses `mqd_t and struct mq_attr from bits/mqueue.h. Declares mq_open`, `mq_close`, `mq_getattr`, `mq_setattr`, `mq_unlink`, `mq_notify`, `mq_receive`, `mq_send`, and, with advanced realtime plus X/Open 2000, timed receive/send variants.

## Control Flow
Feature macros gate almost the whole surface: basic APIs require `__UCLIBC_HAS_REALTIME__`; timed APIs require both `__USE_XOPEN2K` and `__UCLIBC_HAS_ADVANCED_REALTIME__`.

## Dependencies
Depends on `<features.h>`, `<sys/types.h>`, `<fcntl.h>`, `bits/siginfo.h`, `<time.h>`, `and bits/mqueue.h` under realtime gates.

## Integration Points
Integrates with POSIX realtime library/kernel message queues and signal notification via `struct sigevent`.

## Risks
If declarations are visible without matching libc/kernel support, links or runtime calls will fail. Variadic `mq_open()` requires callers to provide mode and attributes only with `O_CREAT`.

## Test/Build Signals
Configuration tests should verify symbols appear only in realtime-enabled builds. Runtime smoke tests can create, send, receive, and unlink a queue.

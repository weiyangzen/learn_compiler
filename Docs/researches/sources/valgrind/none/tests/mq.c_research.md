# Research: sources/valgrind/none/tests/mq.c

## Purpose

`mq.c` exercises POSIX message queue syscalls under Valgrind when `<mqueue.h>` is available. It creates a queue, opens it for reading, unlinks the name, sends and receives a message, checks notification and attributes, and closes descriptors.

When message queues are unavailable at compile time, the fallback `main()` exits zero.

## Important APIs/Data Structures

- `MSGMAX` is 10 and `MSGSIZEMAX` is 1024, used to initialize `struct mq_attr`.
- `mqa` carries requested and later observed queue attributes.
- `mqa2` receives old attributes from `mq_setattr`.
- `mqdw` and `mqdr` are write-only and read-only message queue descriptors.
- `buffer[MSGSIZEMAX]`, `priority`, and `len` capture the received message.

## Control Flow

With `HAVE_MQUEUE_H`, `main()` creates `/valgrind-mqueue` with `O_CREAT|O_EXCL|O_WRONLY`. If `mq_open` reports `ENOSYS`, the test exits zero to tolerate kernels without message queue support. It opens the same queue read-only, unlinks the name, sends `PING`, receives it, optionally calls `mq_notify(mqdr, NULL)` outside Solaris, verifies message contents, gets attributes, sets attributes while collecting the old value, and closes both descriptors.

Every failure path prints `perror()` or a corruption message, closes/unlinks what it can, and exits nonzero except the explicit `ENOSYS` skip.

## Dependencies

- Headers: `<sys/types.h>`, `<config.h>`, `<errno.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, and `<fcntl.h>`.
- Conditional dependency: `<mqueue.h>` when `HAVE_MQUEUE_H` is defined.
- Requires POSIX message queue runtime support and often linking with the platform's realtime/message-queue library.
- Solaris-specific behavior is handled with `VGO_solaris`.

## Integration Points

- Integrates with Valgrind syscall wrappers for `mq_open`, `mq_unlink`, `mq_send`, `mq_receive`, `mq_notify`, `mq_getattr`, `mq_setattr`, and `mq_close`.
- The create/open/unlink pattern verifies descriptor lifetime after name removal.
- The message integrity check validates that queue payload data and priority plumbing survive Valgrind mediation.

## Risks

- A stale `/valgrind-mqueue` from a prior failed run can make `O_EXCL` creation fail.
- Platform support differs; both compile-time and runtime skips can reduce coverage.
- The corruption path prints an error but does not immediately exit nonzero, so later operations determine final status.
- Queue limits may reject `MSGMAX` or `MSGSIZEMAX` on constrained systems.

## Test/Build Signals

- Normal pass signal is exit status zero with no output.
- Runtime skip signal is exit status zero when initial `mq_open` fails with `ENOSYS`.
- Failure signals are `perror()` output from one of the message-queue calls or `Message corrupt!`.

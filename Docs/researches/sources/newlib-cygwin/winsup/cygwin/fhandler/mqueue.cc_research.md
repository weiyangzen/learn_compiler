# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/mqueue.cc

## Purpose
`mqueue.cc` implements POSIX message queues for Cygwin. It stores each queue in a filesystem object with a Cygwin-specific NT stream suffix, maps the queue storage through an NT section, uses named kernel objects for locking and wait conditions, and exposes both POSIX message operations and a small `/proc`-style readable status file.

## Important APIs/Data Structures
- `fhandler_mqueue` derives from `fhandler_disk_file` and implements `open`, `mq_open`, `mq_getattr`, `mq_setattr`, `mq_notify`, `mq_timedsend`, `mq_timedrecv`, `read`, `lseek`, `fstat`, `fcntl`, `dup`, `fixup_after_fork`, `ioctl`, and `close`.
- `defattr` supplies Linux-like default queue attributes: 10 messages, 8192-byte messages, and no current messages.
- `mq_info` fields accessed here include mapped section handle, section size, mutex, send/receive events, mapped `mq_hdr`, mode, and magic number.
- `mq_hdr` stores queue attributes, wait count, notification PID and event, list heads, free-list head, and magic.
- `msg_hdr` stores message priority, length, and linked-list next index; message payload follows the header in mapped storage.
- `filebuf`, `filesize`, and `position` implement the status text returned by `read` and navigated by `lseek`.

## Control Flow
`open` validates that the path under `/dev/mqueue` has a single valid basename, strips irrelevant open flags, and delegates to `mq_open`. `mq_open` validates flags, appends the queue stream suffix to the NT path, creates the queue stream exclusively for `O_CREAT`, or opens an existing stream with retry on sharing violations. Newly created queues validate requested attributes, size the stream, map the section, initialize the header and free list, and set file access. Existing queues query stream size, map the section, and verify the magic number.

`_mqinfo` creates or opens named synchronization objects based on the queue name: a mutant mutex plus send and receive notification events. It then creates an NT section backed by the queue stream, maps it into the process, and stores `mqi_hdr`. On failures it closes any partially created objects and converts the NT status to errno.

After open, `mq_open_finish` closes the queue stream handle. On success it reopens the default stream read-only for descriptor-style operations such as `fstat` and status `read`; if that fails, the fhandler becomes no-handle. On failed creation it marks both queue stream and default stream for deletion.

Message send locks the queue, validates priority and size, optionally fires a registered signal notification when transitioning from empty to nonempty with no waiters, waits for space unless nonblocking, removes a message slot from the free list, inserts it into the priority-sorted message list, signals receivers when the queue was empty, increments current message count, and unlocks. Receive locks the queue, validates caller buffer size, waits for a message unless nonblocking, removes the head message, copies payload and priority, returns the slot to the free list, signals senders when the queue was full, decrements current message count, and unlocks.

Timed waits release the mutex, wait on the event plus signal/cancel/timer objects, and reacquire the mutex before returning. `mq_notify` records or clears one notifying process. `mq_getattr` and `mq_setattr` combine per-open nonblocking state with per-queue attributes. `read` and `lseek` generate a status line showing queued bytes, notification mode, signal number, and notification PID.

## Dependencies
- NT file, section, event, mutant, mapping, and timer APIs.
- Cygwin shared parent directory helpers, `everyone_sd`, signal delivery, process identity, cancellation, wait-signal integration, time conversion, and errno conversion.
- POSIX mqueue definitions from `<mqueue.h>`, including `mq_attr`, `sigevent`, `MQ_PRIO_MAX`, and `SIGEV_SIGNAL`.
- Filesystem metadata and descriptor behavior inherited from `fhandler_disk_file`.

## Integration Points
- Queue names live under `/dev/mqueue`, but storage is an NT stream attached to the resolved backing path.
- Descriptor `read` reports status rather than receiving messages; POSIX message transfer uses the `mq_*` methods.
- Fork and dup duplicate section and synchronization handles, then map the section in the target process.
- Signal notification integrates with `sigqueue` and is cleared after firing.
- `fstat` uses disk-file metadata and then overrides size and device fields for the mqueue view.

## Risks
- Queue storage uses linked-list offsets inside a mapped file; corrupted headers, wrong sizes, or stale non-queue files are guarded only by the magic check.
- Timed wait logic must handle signals, cancellation, absolute timers, mutex release, and mutex reacquire in the correct order.
- `mq_notify` depends on PID liveness checks and supports only one registered process.
- Close directly unmaps and closes queue objects and returns success without calling the disk-file close path, so open-finish handle decisions must be correct.
- Attribute maximums are chosen to keep internal sizes manageable; changing them can overflow 32-bit fields or section sizes.

## Test/Build Signals
- Queue creation tests should cover default attributes, explicit attributes, invalid names, invalid flags, `O_CREAT`, `O_EXCL`, permission setup, and cleanup on creation failure.
- Send/receive tests should cover priority ordering, free-list reuse, nonblocking `EAGAIN`, blocking waits, timed waits, oversized messages, and `MQ_PRIO_MAX`.
- Notification tests should cover registration, busy registration, unregister, signal delivery on empty-to-nonempty transition, and stale PID handling.
- Descriptor tests should cover `read`, `lseek`, `fstat`, `fcntl`, dup, fork fixup, and close.
- Build coverage needs NT sections, named events/mutants, timers, signal/cancel integration, and mqueue structure definitions.

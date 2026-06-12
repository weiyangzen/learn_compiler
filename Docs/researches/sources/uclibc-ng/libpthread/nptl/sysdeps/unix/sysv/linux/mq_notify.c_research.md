# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/mq_notify.c

## Purpose
- POSIX message queue notification implementation, including user-space support for `SIGEV_THREAD` notifications via a helper thread and netlink socket.

## Important APIs/Data Structures
- Defines `mq_notify`; internal pieces include `union notify_data`, `once`, `netlink_socket`, `notify_barrier`, `change_sigmask`, `notification_function`, `helper_thread`, `reset_once`, and `init_mq_netlink`.

## Control Flow
- Non-`SIGEV_THREAD` requests go directly to the `mq_notify` syscall. `SIGEV_THREAD` initializes a netlink helper once, packages callback data into a kernel cookie, and the helper thread receives notifications and creates detached callback threads.

## Dependencies
- Depends on mqueue, pthread, signal, socket/netlink, fcntl close-on-exec, not-cancel close, kernel `__NR_mq_notify`, and atfork reset support.

## Integration Points
- Bridges kernel mqueue notification with pthread thread creation and process fork handling.

## Risks
- Cookie size/layout must match kernel expectations; helper thread lifetime, fork reset, signal masks, and copied pthread attributes are subtle resource/concurrency risks.

## Test/Build Signals
- Signals include mq_notify syscall builds, SIGEV_THREAD callback tests, fork-after-init tests, attribute-copy tests, and cleanup when notification is removed.

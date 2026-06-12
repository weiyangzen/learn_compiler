# Research: sources/valgrind/include/vki/vki-xen-schedop.h

## Purpose
This header defines Xen scheduler operation command numbers for Valgrind and the payload for remote domain shutdown. These operations cover yielding, blocking, shutdown, polling, remote shutdown, shutdown-code query, and watchdog control.

## Important APIs/Data Structures
The file defines `VKI_XEN_SCHEDOP_yield`, `block`, `shutdown`, `poll`, `remote_shutdown`, `shutdown_code`, and `watchdog`. The only concrete payload structure is `vki_xen_remote_shutdown`, with a target domain ID and shutdown reason.

## Control Flow
No executable control flow is present. Xen scheduler hypercalls dispatch by command number, and only `remote_shutdown` has a modeled argument structure here.

## Dependencies
It depends on `vki-xen.h` for `vki_xen_domid_t` and common Xen integer definitions.

## Integration Points
Valgrind Xen wrappers use these constants when decoding `__VKI_XEN_sched_op` and its compatibility variants. The remote-shutdown structure supplies the memory layout for privileged scheduler operations.

## Risks
Most scheduler operations have no payload definitions here, so wrapper logic must treat them as scalar or separately modeled operations. Misreading the shutdown reason or domain field would affect memory checks less than ABI correctness, but command numbering must remain exact.

## Test/Build Signals
Builds with Xen support validate inclusion. Runtime signals are Xen guest or toolstack calls to scheduler operations, especially remote shutdown paths.
